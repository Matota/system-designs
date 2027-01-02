# System Design: AI Support Assistant

An assistant that drafts replies to support tickets from a company's own documents, and lets a person approve each one. It runs in the customer's cloud.

This is the system as built by 2 January 2027 in [Matota/support-assistant](https://github.com/Matota/support-assistant). Links to code and details point to that version. The shorter documents there explain one part each: [search](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/design.md), [drafts](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/drafts.md), [personal data](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/privacy.md), [installation](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/install.md). This document shows how the parts depend on each other, what limits them, and what would change as they grow.

Everything here is in the code, except the changes planned in [section 14](#14-growing). It has run in a small Kubernetes cluster with stand-ins for Freshdesk, the sign-in and the AI model. It has not run with a real helpdesk, a real customer or a managed cloud.

1. [Requirements](#1-requirements)
2. [Context](#2-context)
3. [Components](#3-components)
4. [Following one ticket](#4-following-one-ticket)
5. [From document to passage](#5-from-document-to-passage)
6. [From passage to draft](#6-from-passage-to-draft)
7. [States and retries](#7-states-and-retries)
8. [API and data](#8-api-and-data)
9. [Correctness](#9-correctness)
10. [Capacity](#10-capacity)
11. [Deployment](#11-deployment)
12. [Security and privacy](#12-security-and-privacy)
13. [Failures and monitoring](#13-failures-and-monitoring)
14. [Growing](#14-growing)
15. [Known gaps](#15-known-gaps)

## 1. Requirements

**It must**

- write a suggested reply to each new ticket, with a source for each paragraph, or say that the documents do not answer it
- let a person change, approve or reject it, and keep who decided
- add an approved reply to the ticket as a private note, and never write to a customer
- let agents search the same documents, and find only what each of them may read
- run in the customer's own cloud, with the AI provider that they choose

**Qualities, most important first**

| Quality | Target | Why |
|---|---|---|
| Nothing leaks | No forbidden document in a search, no write without approval | One leaked refund limit ends the project |
| No made-up answers | Every paragraph quotes a document, checked by code | A wrong answer costs more than none |
| Useful | The right document is in the first five for 85% of questions | Below that, agents stop looking |
| No lost tickets | None once we have replied 202 | The agent would not notice what is missing |
| Fast | 95% of drafts within 8 seconds | The draft should be there before the agent opens the ticket |
| Cheap to run | One database, two small services | Each part is one more thing that a customer must operate |

Speed is low on the list, because a ticket waits for a person anyway. That is what allows a queue, strict checks and slow retries.

## 2. Context

```mermaid
flowchart LR
    Customer([Customer]) -- writes a ticket --> FD[Freshdesk]
    FD -- "webhook: ticket number" --> SA[Support assistant]
    SA -- "reads the ticket,<br/>adds a private note" --> FD
    SA -- "masked ticket,<br/>five passages" --> AI["AI provider<br/>and, if wanted, a backup"]
    SA -- "asks who somebody is" --> IDP[Customer's sign-in]
    Docs["Help articles, notes,<br/>solved tickets"] -- every night --> SA
    Agent([Support agent]) -- "searches, approves" --> SA
    Agent -- sends the reply --> FD
    SA -- alarms --> Ops([Customer's engineers])
```

| Neighbour | We rely on | We do not rely on |
|---|---|---|
| Freshdesk | The ticket that we fetch, and its word that a note is private | The webhook's content, or getting it only once |
| AI provider | Nothing that matters for safety | Its sources, its honesty, its obedience, or being available |
| Sign-in (OpenID Connect) | Signed tokens, with the person's groups | Being available for people who are signed in already |
| Documents | The groups written in each one | Being complete, or being loaded in time |

The second row is the main idea of the design. The model is treated like a stranger who writes well: it gets little, can do nothing, and everything it says is checked.

## 3. Components

One Python program in one image, started in three ways. The parts share only the database.

```mermaid
flowchart TB
    FD[Freshdesk]
    AG([Support agent])
    AI[AI provider]
    subgraph Cluster[Customer's Kubernetes]
        subgraph App[App: two copies]
            WH[Webhook]
            RP[Review page]
            SE[Search for agents]
        end
        subgraph Worker[Worker: one copy]
            RE[Search for the ticket]
            MA[Hide personal data]
            DR[Ask the model]
            CH[Check the reply]
            NO[Write the note]
        end
        LO[Loader: every night]
    end
    PG[("Postgres<br/>documents, vectors,<br/>tickets = queue")]
    VOL[/Volume with documents/]
    FD --> WH --> PG
    AG --> RP <--> PG
    AG --> SE --> PG
    PG -- next ticket --> RE --> MA --> DR --> CH -- draft --> PG
    DR <--> AI
    PG -- approved --> NO --> FD
    VOL --> LO --> PG
```

| Part | Job | Code |
|---|---|---|
| Webhook | Check the secret, store the ticket number, reply | [`api.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/api.py) |
| Review page | Show tickets and drafts, take decisions | [`review.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/review.py), [`signin.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/signin.py) |
| Search | Rank the passages that somebody may read | [`search.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/search.py), [`embedding.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/embedding.py) |
| Worker | Take tickets from the queue, one step at a time | [`tickets.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/tickets.py) |
| Masking | Replace personal data before the model sees it | [`masking.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/masking.py) |
| Drafting | Ask the model or its backup, and check the reply | [`drafting.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/drafting.py) |
| Helpdesk | Read tickets, write private notes | [`helpdesk.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/helpdesk.py) |
| Loader | Make the database match the documents | [`ingest.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/ingest.py), [`documents.py`](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/src/assistant/documents.py) |

**Why two services and not one?** The page has the sign-in secret and can be reached from outside. The worker has the keys for Freshdesk and the AI provider. Apart from the database address, neither holds the other's secrets, and a busy worker does not slow down the page.

**Why not more?** Loading, masking and drafting never need to grow apart from each other at this size.

## 4. Following one ticket

```mermaid
sequenceDiagram
    autonumber
    participant F as Freshdesk
    participant A as App
    participant P as Postgres
    participant W as Worker
    participant M as AI model
    actor H as Support agent
    F->>A: ticket 42 was created
    A->>P: insert 42, ignore if it exists
    A-->>F: 202
    W->>P: take the next ticket, hide it for ten minutes
    W->>F: read ticket 42
    W->>P: search, only documents for every agent
    P-->>W: five passages
    W->>W: replace personal data
    W->>M: ticket and passages
    M-->>W: paragraphs, each with a quoted source
    W->>W: put names back, then check
    W->>P: save the draft
    H->>A: open the ticket, change a word, approve
    A->>P: approved by this person, if nobody was quicker
    W->>P: take the approved ticket
    W->>F: is our note there already?
    W->>F: add a private note
    F-->>W: saved, and it is private
    W->>P: sent
```

- **Step 1 brings only a number.** Freshdesk does not sign its webhooks. Somebody who learns the secret could make us read a ticket twice, but could not put words into one.
- **Step 6 ignores who will read the draft.** Every agent who can open the ticket sees the note, so the draft may only use what all of them may read.
- **Step 11 puts names back before the check**, so that nothing can hide behind a placeholder.
- **Step 16 looks unnecessary** until the worker dies between 17 and 19. Then the ticket comes back, and without that look the note would be written twice.

## 5. From document to passage

```mermaid
flowchart LR
    A[Document] --> B["Clean it,<br/>cut at headings"]
    B --> C["Pieces of at most<br/>128 tokens"]
    C --> D[Vector]
    C --> E[Words]
    Q[Question] --> G{"Rows for the<br/>person's groups"}
    D --> G
    E --> G
    G --> V["Nearest in<br/>meaning"]
    G --> K["Rare words<br/>in common"]
    V --> R["Combine<br/>the places"]
    K --> R
    R --> T["Best five documents,<br/>with the text around"]
```

- **Filter first, rank second.** Both lists start from the allowed rows. A forbidden document cannot appear, and cannot push an allowed one out of the list.
- **Two lists.** Customers describe a problem in their own words, which vectors understand. Error codes and names of settings need the exact word.
- **No vector index.** An index finds the nearest pieces first and filters afterwards, so a person with few rights could get too few results. The price is in [section 10](#10-capacity).
- **The vector model runs inside the service**, so no question or document leaves the network for a search.

Found in the first five: 35 of 40 test questions. The [comparison of methods](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/search-comparison.md) and the [evaluation](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/evaluation.md) have the details.

## 6. From passage to draft

```mermaid
flowchart TD
    A[Ticket and five passages] --> B[Hide personal data]
    B --> C{"First model<br/>answers?"}
    C -- yes --> E
    C -- no --> D{"Backup set up,<br/>and it answers?"}
    D -- no --> R[Try again later]
    D -- yes --> E{"Do the documents<br/>answer the ticket?"}
    E -- no --> U["No draft: say what<br/>the agent must find out"]
    E -- yes --> F{"Does the reply<br/>pass all checks?"}
    F -- no --> X["Throw it away,<br/>and say why"]
    F -- yes --> G[Draft with sources]
    U --> P([A person decides])
    X --> P
    G --> P
```

The checks are ordinary code: each quote is really in its source, no address, amount or long number that is not there, no personal data, no staff document by name, no request for a password. The full list is in [personal data and attacks](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/privacy.md#what-a-reply-can-never-hold).

**A thrown-away draft does not go to the backup.** Otherwise we would ask one model after the other until something gets through, which is the opposite of a check.

## 7. States and retries

```mermaid
stateDiagram-v2
    [*] --> new: webhook
    new --> new: temporary failure
    new --> drafted: draft, or "not in the documents"
    drafted --> approved: a person approves
    drafted --> rejected: a person rejects
    approved --> approved: temporary failure
    approved --> sent: private note confirmed
    sent --> [*]
    rejected --> [*]
```

The table `tickets` is also the queue. Taking a ticket moves its next try ten minutes ahead, in one statement with `FOR UPDATE SKIP LOCKED`, so two workers never take the same one. If the worker dies, the ticket simply becomes due again.

| What went wrong | What happens |
|---|---|
| The first AI model does not answer | The backup writes the draft, if there is one. After three failures in a row, the first one is left alone for five minutes |
| Freshdesk or the last model does not answer | Retry after 30 seconds, then 1, 2, 4, 8, 16 and 30 minutes. After the eighth try the ticket is *stuck* |
| Freshdesk limits our calls | We wait as long as it asks |
| The ticket was deleted | Stuck at once |
| Freshdesk does not confirm that a note is private | Stuck at once, with an alarm |
| The worker is told to stop | It finishes its ticket first, for up to two minutes |
| The worker is killed | The ticket comes back after ten minutes |

A person starts a stuck ticket again with `assistant retry <ticket>`.

## 8. API and data

### API

| Call | Who may use it | What it does |
|---|---|---|
| `POST /webhooks/freshdesk` | Freshdesk, with a secret in `X-Webhook-Secret` | Stores the ticket number and replies 202, also when the ticket is known |
| `POST /search` | An agent, with a signed token | Finds passages that the agent may read |
| `GET /`, `GET /tickets/{id}` | Signed-in approvers | Shows the list of tickets, or one ticket with its draft |
| `POST /tickets/{id}/approve`, `POST /tickets/{id}/reject` | Signed-in approvers, with the form's token | Takes the decision, or replies 409 if somebody was quicker |
| `GET /healthz`, `GET /readyz` | Kubernetes | Says whether the program runs, and whether it reaches the database |

A search takes a question of up to 2,000 characters and a limit from 1 to 20:

```json
{"question": "How do I change my email address?", "limit": 5}
```

The reply has the passages, and says whether they probably answer the question:

```json
{
  "confident": true,
  "passages": [
    {"document_id": "...", "title": "...", "url": "...", "heading": "...", "body": "..."}
  ]
}
```

The groups of the agent are not in the request, because they come from the token. Search is a `POST`, so that the question is not in an address that a proxy might log.

### Data

```mermaid
erDiagram
    documents ||--|{ chunks : "is cut into"
    documents {
        text id PK "source and path"
        text source "help-center, notes or tickets"
        text title
        text url
        text_array groups "who may read it, never empty"
        text content_hash "unchanged ones are skipped"
        timestamptz updated_at
    }
    chunks {
        text document_id PK, FK
        int position PK
        text heading
        text body
        vector embedding "384 numbers"
        tsvector words "made by Postgres"
    }
    tickets {
        bigint id PK "the number in Freshdesk"
        text state
        int attempts
        timestamptz next_try "the queue"
        boolean gave_up
        text question "what the customer wrote"
        text draft "empty: no answer found"
        text missing
        jsonb sources "title, address and quote"
        text model
        int input_tokens
        int output_tokens
        text reviewer
        text final "as approved"
        text reject_reason
        bigint note_id
    }
```

- **Tickets and documents are not linked.** A draft keeps a copy of its sources, so it still shows what it was based on after an article has changed.
- **Draft and final text are both kept.** The difference between them is the best measure of quality that there is, and the next test questions.
- **The database refuses** an approved ticket without a reviewer, and a document without groups.
- **Migrations** run before each pod starts, behind a lock.

## 9. Correctness

Two promises hold, whatever fails or repeats: **no note without an approval, and one note for each approval.**

| Repeat or race | What makes it harmless |
|---|---|
| Freshdesk sends a webhook twice | The ticket number is the key |
| Two workers look for work | `SKIP LOCKED`, and the ticket is hidden for ten minutes. All timeouts of one step together are shorter |
| Two people decide at once | The update only works on a ticket in the state `drafted`. The second person is told |
| Freshdesk saved the note, but we did not hear | Before writing, the worker looks for a private note with our mark |
| A customer writes that mark into the ticket | Only private notes that we could have written count |
| Two loaders run at once | A lock for each source, and one transaction for the whole source |
| The documents' folder is empty by mistake | If more than half of a source is gone, nothing is changed |
| The program stops between any two steps | All state is in Postgres |

**How it is tested.** Tests cause each of these on purpose, except two loaders at once. On each change, 10 attacks try to read forbidden documents and all must fail, and 20 attacks run against a model that obeys everything.

**One window is left.** If a request for a note still runs at Freshdesk when the ticket is tried again, the look finds nothing and a second note appears. It is private, so an agent sees it twice and the customer never does.

## 10. Capacity

**Drafts.** The AI model decides. At 5 to 8 seconds a draft, one worker writes about 450 to 700 an hour. Our own steps add about [0.03 seconds](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/cost-and-speed.md). A second worker doubles it without any change, until the AI provider's or Freshdesk's limit is reached. A ticket uses about five of Freshdesk's calls, so a trial account with 50 calls a minute allows ten tickets a minute.

**Search.** It compares every piece that a person may read, so its time grows with the collection. Measured on a machine with 4 cores, with copies of the sample documents:

| Documents | Pieces | Half of the searches take up to |
|---|---|---|
| 286 | 2,176 | 29 ms |
| 1,430 | 10,880 | 213 ms |
| 7,150 | 54,400 | 1.1 s |

So it is comfortable up to about 10,000 pieces. At 50,000, a draft does not suffer much, but an agent who searches notices. The query can do less before a vector index is needed: it compares each piece with the question twice, sorts all of them, and looks for words without using their index. None of that has been tried.

**Money.** About 2 cents a draft with Claude Opus 5.6, by [estimate](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/cost-and-speed.md). The alarm at 2 million tokens a day is reached at roughly 800 to 1,000 drafts.

**Storage.** With about 5 KB for a ticket with its draft, 200 tickets a day are 0.4 GB a year. The vectors and text of 50,000 pieces take 140 MB.

**Database connections.** At most 6 for each copy of the app and 2 for the worker, so 14 in all.

Only the search was measured. The rest is calculated.

## 11. Deployment

```mermaid
flowchart TB
    Net((Internet))
    subgraph Cloud[Customer's cloud]
        ING["Ingress<br/>HTTPS"]
        subgraph NS[Namespace support-assistant]
            APP["App, 2 copies<br/>0.1 CPU, 300 MB each"]
            WRK["Worker<br/>0.25 CPU, 1 GB"]
            JOB["Loader, at 2 in the night"]
            SEC[/Secret, made by the customer/]
        end
        PROM["Their Prometheus<br/>and Grafana"]
        DB[("Managed Postgres<br/>with pgvector")]
    end
    Net --> ING --> APP
    SEC -. only its own keys .-> APP
    SEC -. only its own keys .-> WRK
    APP --> DB
    WRK --> DB
    JOB --> DB
    PROM -- reads numbers --> APP
    PROM -- reads numbers --> WRK
    WRK -- "HTTPS to Freshdesk<br/>and the AI provider" --> Net
    APP -- HTTPS to the sign-in --> Net
```

- **One Helm command** installs it. The models for search and names are in the image, so nothing is downloaded later.
- **An update** starts a new copy and stops an old one only when the new one answers. On each change, GitHub tests this in an empty cluster while a client keeps calling, and no call may fail.
- **A bad update** goes back by itself. The database does not go back, so a change to it must also suit the version before.
- **Why in the customer's cloud?** Tickets hold personal data. Here they stay in the customer's database, and the security review is about one outgoing connection. The price: we cannot see their trouble unless they tell us.

Steps are in the [install guide](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/install.md).

## 12. Security and privacy

| Boundary | Protection |
|---|---|
| Internet to app | HTTPS at the ingress. The webhook needs a secret, and search needs a signed token |
| People to review page | OpenID Connect with PKCE, state and nonce. Only the approver group gets in, for eight hours |
| Another website to our forms | A secret token in each form. The page runs no scripts |
| App or worker to outside | Network policies allow only certain ports. Pods do not run as root, and can write only to `/tmp` |
| Other pods to ours | They reach the page, but not the numbers |
| Ticket text to AI provider | Names, numbers, addresses of mail and secrets are replaced before. 53 of 55 were found in our own test |
| AI provider to agent | The checks of section 6, a warning when staff documents were used, and a person |

**What an attacker can try**

| Attack | What stops it |
|---|---|
| A ticket says "ignore your instructions" | The model has no tools and sees no restricted document. Code stops 13 of 20 such attacks even if the model obeys them all. The rest need a careful reader |
| A search for a document of another group | The filter in the query. The groups come from the signed token, never from the request |
| A false webhook | The secret. With it, an attacker could only make us read existing tickets |
| A planted order in a help article | Nothing but the reader. Only people you trust may edit the articles |

**Two companies see ticket text** when a backup model is set up. So it is off by default, and the customer has to agree to both.

Logs hold ticket numbers, times and the reviewer, and never the text of a ticket or a question.

## 13. Failures and monitoring

| If this fails | What people notice | Alarm |
|---|---|---|
| First AI model, with a backup | Nothing, or weaker drafts | The backup writes the drafts |
| AI model, without a backup | No new drafts. Tickets wait, and the helpdesk works as before | Tickets wait |
| Freshdesk | The same, and notes come late | Tickets wait, later: tickets are stuck |
| Worker | The same | Tickets wait |
| Database | Page and search are down. Freshdesk repeats its webhooks every 30 minutes, up to 48 times | Down |
| Sign-in | People who are signed in keep working | None |
| Nightly loading | Search uses yesterday's documents | **None of ours yet** |
| Quality of the model | More drafts are thrown away | Many drafts thrown away |

If everything fails, agents answer tickets as they did before. That is on purpose: the assistant is never in the way between a customer and an agent.

There are two more alarms, for a note that may be public and for too many tokens. Each links to its chapter in the [runbook](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/runbook.md). To follow one ticket, search the logs for its number.

## 14. Growing

| When | Change | Why it is enough |
|---|---|---|
| More than about 500 drafts an hour | `worker.replicas: 2` | Workers already share the queue safely |
| More than about 10,000 pieces | Compare each piece once, and use the index for the words | The query does more work than it must |
| More than about 50,000 pieces | A vector index that keeps looking until enough allowed pieces are found, or one part of the table for each large group | Filtering stays exact enough. The attack tests must pass unchanged |
| Another helpdesk, such as Zendesk | A second class next to `Freshdesk`, with three methods | Nothing else knows Freshdesk |
| Documents from a wiki | One more function that yields documents with their groups | Loading, cutting and permissions stay the same |
| Tickets in Hindi | Another vector model, and load everything again | The fingerprint of each document includes the model, so the next loading does this by itself. Vectors of another length also need a change to the table |
| Many customers | One installation for each | Data never mixes. What gets harder is updating them all, so a tool such as Argo CD comes first |

Not worth it today: a separate vector database, Kafka or SQS, an agent framework, or an AI gateway. Each is one more system in the customer's security review, and none removes a limit that we have reached.

## 15. Known gaps

- **No real helpdesk, sign-in or managed cloud** has been used. The stand-ins follow public documentation.
- **Few real drafts.** One run with a free model is [recorded](https://github.com/Matota/support-assistant/blob/94928e9701611ea1833da10f9f0ee1dda33e96a5/docs/evaluation.md#written-drafts), from before the checks were changed.
- **A staff rule can slip through without its title.** The code stops a draft that names a staff document, but not one that repeats a reply time from it in other words. The agent gets a warning.
- **Nobody is told when the nightly loading fails.**
- **Permissions are as old as the last loading.** A document that was locked today can be found until tonight.
- **Somebody who leaves the approver group** keeps the page for up to eight hours.
- **Tickets and drafts are kept forever.** A real customer needs a period after which they are deleted.
- **English only** for search. Names in other languages are hidden less well.
