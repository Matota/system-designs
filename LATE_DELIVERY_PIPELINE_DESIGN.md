# System Design: Late-Delivery Data Pipeline

A logistics company ships for many brands, with three carriers. Each carrier sends a daily file with its own columns, dates and status codes. Today, brands hear about late parcels from angry customers. This system reads the files, finds parcels that are late or will be, and tells each brand about its own.

**Status: design only.** Nothing is built yet. The database parts were tried on Postgres 16 with invented data. Numbers from that trial are marked as measured, and all others are assumptions or calculations.

1. [Requirements](#1-requirements)
2. [Context](#2-context)
3. [Components](#3-components)
4. [Following one file](#4-following-one-file)
5. [One format for all carriers](#5-one-format-for-all-carriers)
6. [What late means](#6-what-late-means)
7. [Data](#7-data)
8. [Keeping brands apart](#8-keeping-brands-apart)
9. [API](#9-api)
10. [Correctness](#10-correctness)
11. [Capacity and cost](#11-capacity-and-cost)
12. [Failures and monitoring](#12-failures-and-monitoring)
13. [Decisions](#13-decisions)
14. [Growing](#14-growing)
15. [Open questions](#15-open-questions)

## 1. Requirements

**It must**

- read daily files from three carriers, and a fourth one without new code
- show each parcel's status, its promised date, and whether it is late or at risk
- send each brand one Slack message after each load, with what is new
- keep rows that it cannot read, with the reason, and load them again after a fix
- never show one brand anything of another

**Assumed size:** 50 brands, 100,000 new parcels a day, six scans for each parcel. A scan is one event in a parcel's life, such as "arrived in Pune".

| Quality | Target | Why |
|---|---|---|
| Brands stay apart | No row of another brand, ever | Brands compete with each other |
| No silent gaps | A missing file is reported the same morning | No file looks just like no late parcels |
| Right | A repeated or corrected file never counts twice | Brands argue with carriers about these numbers |
| Fresh enough | On the dashboard within an hour of the upload | Carriers send one file a day |
| Cheap | Small enough to run on one database | The customer pays for each brand |

**Not included:** live maps, choosing a carrier, refunds.

## 2. Context

```mermaid
flowchart LR
    C["Carriers"] -- daily files --> B([Brand's staff])
    B -- upload --> P[Late-delivery pipeline]
    P -- "city and day" --> W[Weather service]
    W -- "rain, heat, wind" --> P
    P -- "what is new today" --> S[Brand's Slack channel]
    B -- opens dashboard --> P
    P -- "missing file, bad mapping" --> O([Logistics company's team])
```

| Neighbour | We rely on | We do not rely on |
|---|---|---|
| Carrier files | Tracking number, status and time of each scan | Complete files, stable columns, order, or arriving only once |
| Weather service | A possible reason for a delay | Being available. Without it, the reason stays empty |
| Slack | Showing the message | Being the record. The dashboard is |

## 3. Components

```mermaid
flowchart TB
    U([Brand's staff]) -- "1. ask for an upload link" --> API[API and dashboard]
    U -- "2. upload" --> S3[/S3: original files/]
    S3 --> EB[EventBridge]
    EB -- "on upload, and every hour" --> JOB
    subgraph JOB[Load job on Fargate]
        direction LR
        R[Read and map] --> L[Load scans] --> D["Build with dbt"] --> N[Queue messages]
    end
    JOB --> PG[("Postgres<br/>scans, parcels,<br/>bad rows, messages")]
    API --> PG
    PG --> M[Message sender] --> SL[Slack]
    JOB <--> WE[Weather service]
    CO[Cognito] -- signed token with the brand --> API
```

| Part | Job |
|---|---|
| Upload link | Allows one upload to the brand's own folder, for 15 minutes and with a size limit |
| Load job | Starts, loads all files that are not loaded yet, and stops |
| dbt | Turns scans into parcels and reports, and tests them |
| Message sender | Sends queued messages, and tries again when Slack refuses |
| API and dashboard | Shows a brand its own parcels |

**The job looks for files by itself.** It compares the folder with the table of loaded files. S3 delivers its events at least once and sometimes late, so an event only says "look now". A lost event costs an hour, not a file.

## 4. Following one file

```mermaid
sequenceDiagram
    autonumber
    participant B as Brand's staff
    participant S as S3
    participant J as Load job
    participant P as Postgres
    participant K as Slack
    B->>S: upload the carrier's file
    S-->>J: look now
    J->>P: lock this brand and carrier
    J->>J: fingerprint (SHA-256)
    J->>P: seen this fingerprint with this mapping?
    J->>J: map each row
    alt more than 5% of the rows are bad
        J->>P: hold the file, keep the reasons
        J->>J: alarm for our team
    else
        J->>P: one transaction: file, scans, bad rows, parcels
        J->>P: queue one message for the brand
    end
    P->>K: 12 parcels newly late, 30 at risk
```

- **Step 4:** the same file again, under any name, changes nothing.
- **The 5% rule** tells apart a few odd rows from a carrier that changed its format. A half-loaded file would look like a quiet day.
- **Step 9 is one transaction.** Nobody sees half a file.

## 5. One format for all carriers

Each carrier has one mapping file. A fourth carrier means one more file and its tests.

```yaml
carrier: bluebird
version: 3
file: {type: csv, separator: ";", encoding: utf-8}
columns:
  tracking_no: AWB_NO
  status: {from: SCAN_CODE, values: {PU: picked_up, IT: in_transit, OFD: out_for_delivery, DL: delivered, RT: returning}}
  happened_at: {from: SCAN_TIME, format: "%d/%m/%Y %H:%M", timezone: Asia/Kolkata}
  promised_on: {from: EDD, format: "%d/%m/%Y", optional: true}
  pincode: DEST_PIN
```

- **Dates are never guessed.** `04/05/2027` is April or May, depending on the carrier. The mapping must say which.
- **An unknown status is a bad row**, not "in transit". Otherwise a new code for "lost" would look fine for weeks.
- **Other columns are dropped.** Names, phone numbers and addresses of customers are not loaded. The original files in S3 still hold them and are deleted after 90 days. Bad rows may hold them too ([section 7](#7-data)).
- **After a fix, the version goes up** and the file is loaded again. Scans that are already there stay as they are.

## 6. What late means

This rule is the product, so it is agreed with the brands before any code.

| State | Rule |
|---|---|
| Delivered on time | Delivered on or before the first promised day |
| Delivered late | Delivered after it |
| Late | Not delivered, and the first promised day is over |
| At risk | Promised for today or tomorrow and not out for delivery, or no scan for 48 hours |
| Unknown | The carrier never gave a promise |

- **The first promise counts.** Carriers move the promised date when they are late. Measured against the newest date, almost nothing would ever be late. Both dates are kept and shown.
- **Days are days in India** (`Asia/Kolkata`), for the promise and for the delivery.
- **"Unknown" has its own number** on the dashboard. Hiding it would make a carrier without dates look perfect.
- **Weather is a possible reason**, never the reason. The page says "heavy rain in Chennai that day", and leaves the conclusion to the reader.

## 7. Data

```mermaid
flowchart LR
    F["files<br/>fingerprint, mapping version"] --> SC["scans<br/>every event, once"]
    F --> BR["bad_rows<br/>original text and reason"]
    SC --> SH["shipments<br/>one row for each parcel"]
    SH --> RE["reports<br/>on time by carrier and week"]
    SH --> ME["messages<br/>waiting for Slack"]
```

```sql
CREATE TABLE files (
  id              bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  brand_id        int NOT NULL,
  carrier         text NOT NULL,
  object_key      text NOT NULL,
  sha256          bytea NOT NULL,
  mapping_version int NOT NULL,
  state           text NOT NULL CHECK (state IN ('loaded', 'held')),
  rows_ok         int NOT NULL,
  rows_bad        int NOT NULL,
  loaded_at       timestamptz NOT NULL DEFAULT now(),
  UNIQUE (brand_id, carrier, sha256, mapping_version)
);

CREATE TABLE scans (
  brand_id    int NOT NULL,
  carrier     text NOT NULL,
  tracking_no text NOT NULL,
  status      text NOT NULL,
  happened_at timestamptz NOT NULL,
  promised_on date,
  pincode     text,
  file_id     bigint NOT NULL REFERENCES files,
  PRIMARY KEY (brand_id, carrier, tracking_no, happened_at, status)
);
CREATE INDEX scans_of_file ON scans (file_id);

CREATE TABLE bad_rows (
  file_id  bigint NOT NULL REFERENCES files,
  brand_id int NOT NULL,
  line     int NOT NULL,
  original text NOT NULL,
  reason   text NOT NULL,
  PRIMARY KEY (file_id, line)
);

CREATE TABLE shipments (
  brand_id       int NOT NULL,
  carrier        text NOT NULL,
  tracking_no    text NOT NULL,
  status         text NOT NULL,
  status_at      timestamptz NOT NULL,
  first_promise  date,
  latest_promise date,
  pincode        text,
  delivered_at   timestamptz,
  PRIMARY KEY (brand_id, carrier, tracking_no)
);
CREATE INDEX shipments_by_promise ON shipments (brand_id, first_promise);

CREATE TABLE messages (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  brand_id   int NOT NULL,
  about      text NOT NULL,
  body       jsonb NOT NULL,
  attempts   int NOT NULL DEFAULT 0,
  next_try   timestamptz NOT NULL DEFAULT now(),
  sent_at    timestamptz,
  UNIQUE (brand_id, about)
);
```

- **A parcel is always worked out from all its scans**, ordered by when they happened and not by when they arrived. A file that comes three days late corrects the past.
- **Delivered stays delivered**, unless a later scan says that the parcel is coming back.
- **`about` names the load**, such as `load-2027-04-05`, so a job that runs twice queues one message.
- **Bad rows hold the original text**, which may contain customer details. They are deleted after 30 days, and only our team sees them in full.

## 8. Keeping brands apart

All brands share the same tables. Postgres itself adds the brand to every query (row-level security):

```sql
CREATE ROLE api;
GRANT SELECT ON shipments TO api;
ALTER TABLE shipments ENABLE ROW LEVEL SECURITY;
CREATE POLICY own_brand ON shipments FOR SELECT TO api
  USING (brand_id = nullif(current_setting('app.brand_id', true), '')::int);
```

For each request, the API opens a transaction and runs `SET LOCAL app.brand_id` with the brand from the signed token.

| Mistake | What happens |
|---|---|
| A developer forgets `WHERE brand_id` | The policy adds it |
| The API forgets to set the brand | No rows |
| A connection is used again for another brand | `SET LOCAL` ended with the transaction. No rows |
| The API connects as the owner of the table | **The policy does not apply.** A check at the start refuses to run with such a role |
| dbt builds the table again from nothing | **The policy is gone with the old table.** Migrations create `shipments` and dbt only merges into it. A test after each build looks for the policy |

The first three were tried and behave like this. The last two are the ones that get people fired, so each has its own automatic test.

Files are apart too: the upload link names the brand's folder, and the brand comes from the folder, never from the file.

## 9. API

| Call | What it does |
|---|---|
| `POST /uploads` | Returns an upload link for a carrier and a day |
| `GET /files` | Lists files with their state, and the number of bad rows |
| `GET /files/{id}/bad-rows` | Shows line, column and reason |
| `GET /shipments?state=late&carrier=bluebird` | Lists parcels, 100 at a time |
| `GET /shipments/{carrier}/{tracking_no}` | Shows one parcel with its scans |
| `GET /reports/on-time?from=2027-04-01&to=2027-04-30` | Share on time, late and unknown, for each carrier |

```json
{
  "carrier": "bluebird",
  "tracking_no": "BB10023311",
  "state": "late",
  "first_promise": "2027-04-03",
  "latest_promise": "2027-04-06",
  "last_scan": {"status": "in_transit", "happened_at": "2027-04-02T18:40:00+05:30"},
  "possible_reason": "Heavy rain in Chennai on 2 April"
}
```

No call takes a brand, because it comes from the token. Somebody else's parcel gives 404, the same as one that does not exist.

## 10. Correctness

| Repeat or race | What makes it harmless |
|---|---|
| The same file is uploaded twice | The fingerprint is unique |
| The carrier sends a longer file with yesterday's rows | The key of a scan is the event itself |
| Scans arrive in the wrong order | The time of the scan decides |
| Two jobs start together | A lock for each brand and carrier |
| The job dies halfway | One transaction. The next job starts the file again |
| Slack got the message, but we did not hear | The message may appear twice. Slack has no way to prevent this, and twice is better than never |
| A carrier removes a wrong scan from a later file | **Not noticed.** Files only add. Our team deletes such a scan by hand, and that is logged |

Tried with 600,000 scans: loading all of them a second time changed no parcel.

## 11. Capacity and cost

| What | Result | How we know |
|---|---|---|
| Write one day, 600,000 scans | 3.3 s | Measured, without reading the file |
| Work out its 100,000 parcels | 2.5 s | Measured |
| One brand's late parcels, out of 3 million | 50 ms, or 16 ms with the index on the promise | Measured |
| Scans in one year | 219 million rows, about 33 GB | Calculated from the measured size |
| Parcels in one year | 36.5 million rows, about 5 GB | Calculated from the measured size |

The trial ran on a machine with 4 cores. A small cloud database is slower, but one load a day for each carrier leaves hours to spare.

Scans are split by month once there is a year of them, so that deleting an old month takes a moment.

**Cost.** One small Postgres is most of the bill. The job runs for minutes, and files are small. The goal is less than 2 US dollars a month for each brand with 50 brands, so the whole system may cost 100. That is a limit to check with real prices, not an estimate.

**Weather.** One call for each city and day, kept for good, so 500 cities need 500 calls a day. Open-Meteo's free plan is [only for non-commercial use](https://open-meteo.com/en/terms). A demo may use it, and a real customer needs the paid plan.

## 12. Failures and monitoring

| If this fails | What brands notice | Who hears about it |
|---|---|---|
| A carrier sends no file | The page says "no file since yesterday" | The brand and our team, at 10 in the morning |
| A carrier changes its format | The same. The file is held | Our team, at once |
| A few rows are bad | A number next to the file | Our team, in a daily summary |
| The job fails | Yesterday's numbers, with their date | Our team, if no load worked for two hours after an upload |
| The weather service is down | No possible reason | Nobody. Filled in later |
| Slack is down | The message is late | Our team, after an hour |
| The number of parcels drops by half | Possibly nothing | Our team. Such a file is valid and still wrong |

**Each page shows how old its data is.** An old number without a date is worse than no number.

Backups are restored into an empty database once a month, and the steps are timed. If the database is lost, the files in S3 can rebuild the last 90 days.

## 13. Decisions

| Decision | Instead of | Why | What it costs |
|---|---|---|---|
| Daily files | Streaming with Kafka | Carriers send one file a day, so streaming adds no freshness | New design if carriers offer live events |
| Shared tables with row-level security | One database for each brand | One upgrade instead of 50 | One mistake can expose everyone, so it is tested on each change |
| Postgres | Snowflake or BigQuery | 33 GB a year is small | Large reports compete with the dashboard |
| Mapping files | Code for each carrier | A consultant can add a carrier | Strange formats still need code |
| Hold a bad file | Load what works | Half a day looks like a good day | Somebody must react in the morning |
| dbt | Our own SQL scripts | Tests, order and documentation come with it | One more tool to learn |

## 14. Growing

| When | Change |
|---|---|
| A carrier offers live events | Add a webhook that writes into `scans`. Everything after it stays |
| A report takes more than a few seconds | A read copy of the database, then a warehouse for reports only. About 500 GB is a good time to compare prices |
| One brand must be fully separate | The same program with its own database |
| New carriers every week | Suggest a mapping from a sample file, and let a person approve it |
| Drivers without a connection | A small app that saves proof of delivery offline and sends it later, as one more source of scans |

## 15. Open questions

- **Who uploads?** If carriers can send files themselves, by SFTP or e-mail, the brand's daily work disappears. Ask this first.
- **Do all carriers give a promised date?** If not, who agrees on a number of days for each pincode?
- **Is a parcel late** if nobody was at home on the promised day?
- **Do brands want a message on quiet days?** No message and a broken system look the same.
