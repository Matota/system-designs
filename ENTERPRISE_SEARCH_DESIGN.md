# System Design: Permission-Aware Enterprise Search

One search box for everything that a company has written: files, wiki pages and shared folders. Each person finds what they may open in the original system, and learns nothing about the rest, not even that it exists.

Finding documents is the easy half. This design is mostly about the other half: knowing who may read what, while that changes all day.

**Status: design only.** Nothing is built yet. The permission tables were tried on Postgres 16 with invented data. Numbers from that trial are marked as measured, and all others are assumptions or calculations. The [AI support assistant](./SUPPORT_ASSISTANT_SYSTEM_DESIGN.md) is a small system of the same kind that was really built, and [section 14](#14-decisions) compares the two.

1. [Requirements](#1-requirements)
2. [Context](#2-context)
3. [Components](#3-components)
4. [How permissions are stored](#4-how-permissions-are-stored)
5. [Following one search](#5-following-one-search)
6. [Keeping up with the sources](#6-keeping-up-with-the-sources)
7. [Ranking](#7-ranking)
8. [Ways to leak without showing a document](#8-ways-to-leak-without-showing-a-document)
9. [Data](#9-data)
10. [API](#10-api)
11. [Correctness](#11-correctness)
12. [Capacity](#12-capacity)
13. [Failures and monitoring](#13-failures-and-monitoring)
14. [Decisions](#14-decisions)
15. [Growing](#15-growing)
16. [Open questions](#16-open-questions)

## 1. Requirements

**It must**

- search Google Drive, SharePoint and Confluence together
- show only what the person may open in the source at this time
- notice when access is taken away, also through a group or a folder
- find by meaning and by exact words, such as a project's code name
- open the original, and never become a second place to read documents

**Assumed size:** 20,000 employees, 2 million documents in 20 million pieces, 5,000 groups, 200,000 different sets of permissions, 100,000 searches a day.

| Quality | Target | Why |
|---|---|---|
| No leaks | No result that the person may not open, apart from the delay below | One salary list found by search ends the project |
| Access is taken away quickly | 15 minutes at most, if the source reports it. One day if it does not | This is the first question of each security review |
| Useful | The right document is in the first five for 80% of test questions | Below that, people ask a colleague |
| Fast | 95% of searches within 1 second | People compare it with web search |
| Fresh | A new document can be found within 15 minutes | |

Access that is **given** may arrive late. Access that is **taken away** may not. The design treats the two differently everywhere.

**Not included:** writing into the sources, e-mail and chat messages.

## 2. Context

```mermaid
flowchart LR
    P([Employee]) -- searches --> S[Enterprise search]
    S -- links to the original --> P
    GD[Google Drive] -- "files, permissions" --> S
    SP[SharePoint] -- "files, permissions" --> S
    CF[Confluence] -- "pages, permissions" --> S
    DIR["Company directory"] -- "people, groups" --> S
    P -- signs in --> DIR
    AD([Search team]) -- "test questions, sources" --> S
```

| Neighbour | We rely on | We do not rely on |
|---|---|---|
| Source | Its permissions, which are the truth | Telling us about every change |
| Directory | Who somebody is, and their groups | Telling the sources' local groups, which each source has to tell |

## 3. Components

```mermaid
flowchart TB
    SRC["Sources"] --> CR
    DIR["Directory"] --> GS
    subgraph In[Bringing in]
        CR["Connectors<br/>one for each source"]
        GS["Group sync"]
        PR["Text, pieces, vectors"]
    end
    subgraph Stores
        PG[("Postgres<br/>permissions, documents,<br/>sync state")]
        OS[("OpenSearch<br/>pieces, words, vectors")]
    end
    subgraph Out[Searching]
        Q[Search API]
        RR[Ranking model]
    end
    CR -- permissions first --> PG
    CR -- then the text --> PR --> OS
    GS --> PG
    U([Employee]) --> Q
    Q -- "1. what may this person read?" --> PG
    Q -- "2. search only in that" --> OS
    Q -- "3. check again" --> PG
    Q -- "4. put the best first" --> RR
```

**Postgres knows who may read what. OpenSearch only finds.** OpenSearch is always a little behind, so it never has the last word about permission.

## 4. How permissions are stored

In the sources, most documents have no permissions of their own. They take them from a folder or a space. This design keeps that: an **access list** belongs to the *place* where permissions were set, and documents point to it.

```mermaid
flowchart LR
    subgraph Source
        F["Folder: Finance<br/>shared with finance-team"] --> D1[Budget]
        F --> D2[Forecast]
        F --> SF["Folder: Salaries<br/>own permissions: hr-leads"] --> D3[Salaries 2027]
    end
    L1["Access list 17<br/>finance-team"]
    L2["Access list 18<br/>hr-leads"]
    D1 -.-> L1
    D2 -.-> L1
    D3 -.-> L2
```

| What changes | What we write | In OpenSearch |
|---|---|---|
| Somebody joins or leaves a group | A few rows in Postgres | Nothing |
| A folder with 50,000 documents is shared with another group | One row in Postgres, if no subfolder has its own rules | Nothing |
| A document moves to another folder | The document's list, in Postgres | Its pieces, a little later |
| A subfolder gets its own permissions | A new list, and its documents | Their pieces, a little later |

The obvious way is to write the allowed groups into each piece. Then sharing one big folder means changing hundreds of thousands of pieces, and until that is done the search is wrong. Here the two most common changes take effect with the next search.

**Three rules for cases that are not clear:**

- **"Anyone with the link"** does not count as permission to find. The person has never got the link, and search would hand it out. Such documents are found only by people who are on the list as well.
- **Permissions that we cannot express**, such as "everybody except", make a document invisible. Somebody will complain, and that is the right way round.
- **Administrators** who may open everything in the source do not find everything. Search uses what was shared with them.

## 5. Following one search

```mermaid
sequenceDiagram
    autonumber
    actor P as Employee
    participant Q as Search API
    participant G as Postgres
    participant O as OpenSearch
    participant R as Ranking model
    P->>Q: travel rules for Japan
    Q->>G: access lists for this person and their groups
    G-->>Q: thousands of list numbers
    Q->>O: by words and by meaning, only in these lists
    O-->>Q: 50 pieces
    Q->>G: the list of these documents now, still allowed?
    G-->>Q: 48 are
    Q->>R: put 48 pieces in order
    Q-->>P: 10 documents
```

- **Step 4 filters inside the search.** Filtering afterwards gives a person with few rights an almost empty page. OpenSearch can [apply the filter while it searches the vectors](https://opensearch.org/blog/efficient-filters-in-knn/).
- **A person in 200 groups may read about 23,000 lists.** That is a lot for a filter. OpenSearch takes them as one compressed [bitmap](https://opensearch.org/blog/introduce-bitmap-filtering-feature/), made for such cases.
- **Step 6 is the one that counts.** The pieces may still point to an old list. Postgres has the new one.
- **The ranking model comes after the check**, so no forbidden text is ever sent to it.
- **If fewer than 10 documents are left, the search asks for more.** It never says "2 results were hidden".

**For documents marked as strict**, such as those of the board, one more step asks the source itself whether the person may open it. That is slow, so it is used for a few places only, and a source that does not answer counts as "no".

## 6. Keeping up with the sources

```mermaid
flowchart TD
    N["Source: something changed"] --> C["Ask for all changes<br/>since the last mark"]
    T["Every 10 minutes"] --> C
    C --> K{"What is it?"}
    K -- "access or place" --> A["Write to Postgres<br/>at once"]
    K -- text --> B["Queue: text, pieces, vectors"]
    K -- deleted --> D["Mark as deleted in Postgres,<br/>then remove the pieces"]
    A --> M["Save the new mark"]
    B --> M
    D --> M
    Z["Every night"] --> F["Compare all permissions<br/>with the source"]
    F --> A
```

- **A notification only says "look now".** The list of changes is the truth, so a lost notification costs 10 minutes.
- **Permissions have their own fast lane.** A million new documents that wait for vectors must not delay one removal.
- **Group changes are easy to miss.** Microsoft's list of changed files [does not seem to include them](https://learn.microsoft.com/en-za/answers/questions/1833589/delta-token-does-not-work-for-tracking-permission), because the file itself did not change. So groups have their own sync, every 5 minutes.
- **Groups in groups** are made flat during the sync, so that a search needs no tree.
- **The nightly comparison is not a luxury.** It finds what the source never told us. The number of differences shows how far we can trust the daily way.
- **A mark can expire.** Microsoft then replies [410](https://learn.microsoft.com/en-us/graph/api/driveitem-delta?view=graph-rest-1.0) and wants a full reading. That must work while people search, so old documents stay until the reading is complete.

| Source | How to get changes | What needs care |
|---|---|---|
| Google Drive | `changes.list`, with a mark for each shared drive | Whether a folder's new permissions appear for each child must be tested. Until then, we read its children again |
| SharePoint | `delta`, with the headers for sharing changes | Needs the very strong right `Sites.FullControl.All` to read permissions |
| Confluence | Pages changed since a time | Restrictions of a parent page and of the space count together, so a page may need more than one list |

The last row needs more than the simple model: a person must be on **all** lists of a page. Such a page gets a list of its own with the people who are on all of them, and it is worked out again when one of these lists or their groups change.

## 7. Ranking

1. **By words** (BM25) and **by meaning** (vectors), 100 results each.
2. Combine both by place in the list, and keep 50.
3. Check permissions again.
4. A ranking model reads the question with each piece, and sorts them.
5. Keep the best piece of each document. Newer documents and those opened often get a little more weight.

**Opened by whom?** Only by people in general, as one number. "Popular in your team" can tell somebody what a colleague reads.

**Quality is measured** with 200 real questions, collected from employees in five departments, each with the right document. The set runs before each change. Without it, every discussion about ranking is about taste.

## 8. Ways to leak without showing a document

| Leak | Example | What stops it |
|---|---|---|
| Counting | "About 340 results" for a secret project's name | Count only after the filter, and show "more than 10" |
| Suggestions | The box completes "merger with ..." | Suggest only titles that this person may read |
| Preview | The title is allowed, the text is not | Title and text have the same list |
| Shared cache | One person's results are shown to another | The cache key has the person, and lives for one minute. The second check runs for cached results too |
| Logs | Everybody in IT can read what people searched for | Questions are kept apart, for 30 days, and reading them is logged |
| Time | A search is slower when hidden documents match | Accepted. The filter runs first, so the difference is small, and hard to use |
| Old pieces | A deleted document is still in OpenSearch | The second check |
| AI answers | A summary mixes in a text that the person may not read | The model gets only pieces that passed the second check |

**Documents that were shared too widely** are the biggest surprise. Search leaks nothing there: the folder really was open to everybody, and nobody knew. So before the start, a report lists documents that everybody can read and that contain words like "salary" or "termination". Plan two weeks for this with the customer's security team.

## 9. Data

```sql
CREATE TABLE access_lists (
  id         int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  source     text NOT NULL,
  place      text NOT NULL,
  strict     boolean NOT NULL DEFAULT false,
  checked_at timestamptz NOT NULL,
  UNIQUE (source, place)
);

CREATE TABLE access_entries (
  principal text NOT NULL,
  list_id   int NOT NULL REFERENCES access_lists ON DELETE CASCADE,
  PRIMARY KEY (principal, list_id)
);
CREATE INDEX access_entries_of_list ON access_entries (list_id);

CREATE TABLE memberships (
  person    text NOT NULL,
  principal text NOT NULL,
  PRIMARY KEY (person, principal)
);

CREATE TABLE documents (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  source       text NOT NULL,
  source_id    text NOT NULL,
  list_id      int NOT NULL REFERENCES access_lists,
  title        text NOT NULL,
  url          text NOT NULL,
  content_hash bytea,
  changed_at   timestamptz NOT NULL,
  deleted_at   timestamptz,
  UNIQUE (source, source_id)
);
CREATE INDEX documents_of_list ON documents (list_id);

CREATE TABLE sync_marks (
  source       text NOT NULL,
  part         text NOT NULL,
  mark         text NOT NULL,
  last_success timestamptz NOT NULL,
  PRIMARY KEY (source, part)
);
```

A `principal` is a person or a group, such as `group:finance-team`. `memberships` also has a row for each person as themselves.

Step 2 of the search, and the second check:

```sql
PREPARE lists_for (text) AS
SELECT DISTINCT a.list_id
FROM memberships m JOIN access_entries a USING (principal)
WHERE m.person = $1;

PREPARE still_allowed (text, bigint[]) AS
SELECT d.id, d.title, d.url
FROM documents d
WHERE d.id = ANY ($2)
  AND d.deleted_at IS NULL
  AND EXISTS (
    SELECT 1 FROM memberships m JOIN access_entries a USING (principal)
    WHERE m.person = $1 AND a.list_id = d.list_id);
```

A piece in OpenSearch:

```json
{
  "document_id": 481516,
  "list_id": 17,
  "position": 3,
  "title": "Travel rules",
  "heading": "Flights outside India",
  "body": "...",
  "vector": "768 numbers of one byte",
  "changed_at": "2027-03-12T09:20:00Z"
}
```

## 10. API

| Call | What it does |
|---|---|
| `POST /search` | Searches, with optional filters for source and date |
| `GET /suggest?q=trav` | Completes with titles that the person may read |
| `POST /opened` | Notes that a result was opened, for ranking |
| `GET /admin/sources` | Shows how old each source's documents and permissions are |
| `GET /admin/why?person=...&document=...` | Explains why somebody can or cannot find a document. Each use is logged |

```json
{"question": "travel rules for Japan", "sources": ["drive", "confluence"], "limit": 10}
```

```json
{
  "results": [
    {
      "title": "Travel rules",
      "heading": "Flights outside India",
      "excerpt": "For trips of more than six hours ...",
      "url": "https://drive.google.com/...",
      "source": "drive",
      "changed_at": "2027-03-12T09:20:00Z"
    }
  ],
  "more": true,
  "incomplete": ["sharepoint"]
}
```

- **The person comes from the signed token**, never from the request.
- **`incomplete`** names sources that are left out at the moment, so that nobody believes "there is nothing".
- **`/admin/why` saves the most time.** "Why can't I find it?" is the most common question, and "why can she find it?" the most urgent one.

## 11. Correctness

| Change or race | What happens |
|---|---|
| Access is taken away while a search runs | The second check uses the newest state that we know |
| A document moves to a secret folder, and its pieces are old | OpenSearch still finds it, the second check removes it |
| A document moves to an open folder | It is found a little later. Only usefulness suffers |
| Text arrives before permissions | Not possible. A document needs a list before it can be stored |
| Two syncs write the same document | The newer version wins, by the source's number or time |
| The connector stops halfway | The mark is saved last, so the same changes come again. Writing them twice changes nothing |
| The source did not report a change | The nightly comparison finds it. **Until then the result is wrong** |

**How to test it.** A small company is created in test accounts of each source, with groups in groups and folders with their own rules. A program changes permissions at random. After each change it asks the source and our search the same question for each person: who may read what? Any document that only we allow is a failure.

## 12. Capacity

| What | Result | How we know |
|---|---|---|
| Access lists for a person in 200 groups | 23,000 of 200,000, in 10 ms | Measured |
| The same, with groups kept as an array in each list | 680 ms | Measured, and the reason for the table `access_entries` |
| Second check of 50 documents, out of 2 million | 2 ms | Measured |
| Searches at the busiest time | 17 a second | 100,000 a day in 8 hours, times five |
| Vectors with 768 numbers of one byte | About 20 GB of memory, 40 GB with a copy | Calculated: 1.1 × (768 + 8 × 16) bytes for each piece |
| First reading of 2 million documents | 5 to 6 days at 4 documents a second | Calculated. The sources' limits decide, not we |
| Text to turn into vectors | 4 billion tokens | 20 million pieces with 200 each |

**The first reading takes days, and its cost comes back** each time the vector model changes. So the model is chosen with the 200 test questions and a small part of the documents, before everything is read.

It starts with one department. They get a useful search after a day, and we find the surprises while they are small.

## 13. Failures and monitoring

| If this fails | What people notice | Alarm |
|---|---|---|
| A source's text sync | New documents are missing. The page shows how old the source is | After 1 hour |
| **A source's permission sync** | After 4 hours, the whole source disappears from the results | After 30 minutes |
| Directory sync | After 4 hours, all searches stop | After 15 minutes |
| OpenSearch | No search | Down |
| Postgres | No search. Without permissions there are no results | Down |
| Ranking model | Results are sorted a little worse | After 10 minutes |
| The nightly comparison finds many differences | Nothing | More than 0.1% of the lists |

**Hiding a source after 4 hours hurts**, and that is a decision for the customer's security team. They choose the number, we only suggest one. What is not for sale is a system that goes on with old permissions and tells nobody.

## 14. Decisions

| Decision | Instead of | Why | What it costs |
|---|---|---|---|
| Permissions copied into our database | Asking the source for each search | It would mean a call for each document, and sources limit our calls | A delay when access is taken away |
| A list for each place | Allowed groups in each piece | Folder and group changes touch only a few rows | A filter with thousands of numbers |
| A second check in Postgres | Trusting the index | The index is always late | One more short query |
| OpenSearch | Postgres with pgvector | 20 million pieces, with words, vectors and filter in one query | One more system to run |
| Links to the original | Showing documents ourselves | The source checks again when somebody opens it | No preview of the full text |
| Build it | Microsoft Search, Glean or others | Only if sources or rules are unusual, or data must stay inside | **Most companies should buy this** |

**Compared with the support assistant**, which uses Postgres for everything: it has thousands of pieces, a few groups, and documents that are loaded every night. At that size, one database and a simple filter are better. None of the parts here would have been worth it.

## 15. Growing

| When | Change |
|---|---|
| People want answers, not links | A model writes an answer from the pieces that passed the second check, with a source for each sentence |
| E-mail and chat | Each person's mail has its own list, so their number grows quickly. Test the filter first |
| More than about 100 million pieces | Several indexes, by source or year, and compressed vectors |
| Other programs and AI agents want to search | The same API with the person's own token. Never one strong account for all |
| Employees in several regions | One index for each region, if documents may not leave it |

## 16. Open questions

- **How quickly must access disappear?** 15 minutes is a guess. The answer decides most of the work.
- **Who owns documents that are shared too widely**, and who repairs them before the start?
- **May we get the strong rights** that reading permissions needs? Some security teams refuse, and then that source cannot be included.
- **Which 200 questions** show that it works?
- **Do employees agree** that searches are stored for 30 days? In some countries a works council decides.
