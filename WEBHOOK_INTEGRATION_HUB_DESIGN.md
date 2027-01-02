# System Design: Webhook Integration Hub

Many systems report what happened by calling a URL: a shop has a new order, a payment failed, a parcel arrived. This hub receives such calls for many customers, checks and stores them, and passes them on to each customer's own systems. It tries again when those are down, can send old events again, and keeps one customer's trouble away from the others.

**Status: design only.** Nothing is built yet. The queue was tried on Postgres 16 with invented data. Numbers from that trial are marked as measured, and all others are assumptions or calculations.

1. [Requirements](#1-requirements)
2. [Context](#2-context)
3. [Components](#3-components)
4. [Following one event](#4-following-one-event)
5. [Receiving](#5-receiving)
6. [Retries](#6-retries)
7. [Limits for each customer](#7-limits-for-each-customer)
8. [Replay](#8-replay)
9. [Data](#9-data)
10. [API](#10-api)
11. [Correctness](#11-correctness)
12. [Capacity](#12-capacity)
13. [Security](#13-security)
14. [Failures and monitoring](#14-failures-and-monitoring)
15. [Decisions](#15-decisions)
16. [Growing](#16-growing)
17. [Open questions](#17-open-questions)

## 1. Requirements

**It must**

- receive events from several sources, each with its own signature
- deliver each event to every endpoint that the customer chose, at least once
- try again for three days when an endpoint is down
- let a customer see each attempt, and send events again
- respect a speed limit for each endpoint

**Assumed size:** 200 customers, 500 endpoints, 2 million events a day with 4 KB each, and 300 events a second at the busiest time. An event goes to 1.3 endpoints on average.

| Quality | Target | Why |
|---|---|---|
| Nothing is lost | No event lost once we have replied 2xx | The source will not send it again |
| Customers stay apart | A broken endpoint does not delay the others | This is the usual way such hubs fail |
| Explainable | Each attempt can be seen for 30 days | "We never got it" is the most common support question |
| Fast | 95% of first attempts within 5 seconds | Good enough for orders and payments |

**Not promised:** the right order, and only one delivery. [Section 11](#11-correctness) explains why, and what receivers should do.

## 2. Context

```mermaid
flowchart LR
    SH["Sources:<br/>shop, payments, carrier"] -- "signed calls" --> HUB[Webhook hub]
    HUB -- "signed calls" --> E1["Customer A's systems"]
    HUB -- "signed calls" --> E2["Customer B's systems"]
    AD([Customer's developer]) -- "endpoints, attempts, replay" --> HUB
    HUB -- "your endpoint is down" --> AD
```

| Neighbour | We rely on | We do not rely on |
|---|---|---|
| Source | Its signature, and trying again until we reply 2xx | Order, sending only once, or never missing an event |
| Customer's endpoint | A 2xx means that it has the event | Being up, being fast, or noticing repeats |

Shopify says it openly: apps [should not rely on webhooks alone](https://shopify.dev/docs/apps/build/webhooks), and should also compare from time to time. The hub cannot deliver what it never received, so for important data the customer still needs such a comparison.

## 3. Components

```mermaid
flowchart TB
    SRC[Sources] --> RCV
    subgraph Hub
        RCV["Receiver<br/>checks, stores, replies"]
        PG[("Postgres<br/>events, waiting deliveries,<br/>history")]
        SND["Senders<br/>several copies"]
        UI[API and customer page]
    end
    OUT["Outgoing proxy<br/>blocks private addresses"]
    RCV --> PG
    PG -- "fair share for each endpoint" --> SND
    SND --> OUT --> EP[Customers' endpoints]
    SND -- result --> PG
    UI <--> PG
```

| Part | Job | If it stops |
|---|---|---|
| Receiver | Check the signature, store the event, reply. Nothing else | Sources try again by their own rules |
| Senders | Take due deliveries, call the endpoint, write the result | Events wait, none is lost |
| API and page | Endpoints, attempts, replay | Deliveries go on |
| Outgoing proxy | The only way out | Deliveries wait |

The receiver is small and changes rarely. A new version of the senders or the page never puts incoming events at risk.

## 4. Following one event

```mermaid
sequenceDiagram
    autonumber
    participant S as Source
    participant R as Receiver
    participant P as Postgres
    participant W as Sender
    participant E as Customer's endpoint
    S->>R: order 1001 was paid
    R->>R: check the signature on the exact bytes
    R->>P: one transaction: event, and a delivery for each endpoint
    R-->>S: 202
    W->>P: take due deliveries, for 90 seconds
    W->>E: signed call, at most 15 seconds
    E-->>W: 500
    W->>P: try again in 5 seconds
    W->>P: take it again
    W->>E: the same call, same webhook-id
    E-->>W: 200
    W->>P: move it to the history
```

- **Step 4 comes after step 3.** Replying first is faster, and loses events when the receiver dies between the two.
- **Step 3 also decides who gets the event.** An endpoint that is added later does not get it, unless the customer replays.
- **Step 5 is a loan.** If the sender dies, the delivery is due again after 90 seconds.

## 5. Receiving

Each customer and source has its own address, such as `/in/shopify/c_8Kd2`. The address says whose secret to use. It is not a secret itself.

Each source has a small adapter that answers four questions:

| Question | Shopify, as an example |
|---|---|
| Is the signature right? | HMAC in `X-Shopify-Hmac-Sha256`, over the exact bytes |
| Did we have this already? | `X-Shopify-Webhook-Id` |
| What happened? | The topic, such as `orders/paid` |
| When did it happen? | `X-Shopify-Triggered-At` |

- **Time is short.** Shopify allows [five seconds](https://hookdeck.com/webhooks/shopify/guide-duplicates-ordering-retries-timeouts) for the whole call, and gives up after eight more tries in four hours. This is why the receiver does so little, and why it must not be down for four hours.
- **The body is passed on unchanged.** An adapter that does not know a field does not lose it. Changing the format for each customer is a later step, see [section 16](#16-growing).
- **A wrong signature gives 401**, and is counted but not stored. Otherwise anybody could fill the database.
- **A body over 1 MB gives 413**, before it is read to the end.

## 6. Retries

The waiting times follow the example in [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md), an open description of how to send webhooks:

| Attempt | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| Wait before it | none | 5 s | 5 min | 30 min | 2 h | 5 h | 10 h | 14 h | 20 h | 24 h |

Together that is a little more than three days, so an endpoint that breaks on Friday evening can be repaired on Monday. Up to 20% is added to each wait at random. Without that, everything that failed together comes back together.

| The endpoint replies | We do |
|---|---|
| 2xx | Done |
| 429 or 503 with `Retry-After` | Wait as long as it asks, up to one hour, for the whole endpoint |
| 410 | Switch the endpoint off, and tell the customer |
| 3xx | Count it as failed. A redirect could lead to a private address |
| 400, 401, 404, 422 | Try again like any other error. They often mean a bad release, which is fixed an hour later |
| Nothing within 15 seconds | Try again. It may have worked, so the receiver must expect repeats |

```mermaid
stateDiagram-v2
    [*] --> active
    active --> paused: 5 failures in a row
    paused --> active: a test call works
    paused --> off: nothing worked for 3 days
    active --> off: 410, or by the customer
    off --> active: by the customer
```

**A paused endpoint gets one delivery at a time as a test**, after 1 minute, then 2, 4 and so on up to 30. The others wait and do not use up their attempts. Without the pause, a dead endpoint with 100,000 events would keep the senders busy with waiting for timeouts.

When an endpoint is switched off, its waiting deliveries go to the history as failed. The customer can replay them.

## 7. Limits for each customer

Each endpoint has two limits that the customer can change: **calls a second** (20 at first) and **open calls** (10 at first). The second one matters more. A slow endpoint is protected by it even if nobody knows its speed.

A simple queue would serve the oldest event first, so one customer's sale would delay everybody. Here, senders choose **endpoints** first, the one that waited longest, and then a few deliveries of each:

```sql
WITH served AS (
  SELECT e.id,
         least(e.max_open - o.n,
               floor(least(e.per_second, e.tokens + e.per_second * extract(epoch FROM now() - e.refilled_at))))::int AS free
  FROM endpoints e
  CROSS JOIN LATERAL (
    SELECT count(*) AS n FROM deliveries d WHERE d.endpoint_id = e.id AND d.state = 'open') o
  WHERE e.state = 'active'
    AND o.n < e.max_open
    AND least(e.per_second, e.tokens + e.per_second * extract(epoch FROM now() - e.refilled_at)) >= 1
    AND EXISTS (
      SELECT 1 FROM deliveries d
      WHERE d.endpoint_id = e.id AND d.state = 'waiting' AND d.next_try <= now())
  ORDER BY e.served_at
  LIMIT 20
  FOR UPDATE OF e SKIP LOCKED
), picked AS (
  SELECT d.id, d.endpoint_id
  FROM served s
  CROSS JOIN LATERAL (
    SELECT id, endpoint_id FROM deliveries
    WHERE endpoint_id = s.id AND state = 'waiting' AND next_try <= now()
    ORDER BY priority, next_try
    LIMIT s.free
    FOR UPDATE SKIP LOCKED) d
), spent AS (
  UPDATE endpoints e
  SET served_at = now(),
      refilled_at = now(),
      tokens = least(e.per_second, e.tokens + e.per_second * extract(epoch FROM now() - e.refilled_at)) - p.n
  FROM (SELECT endpoint_id, count(*) AS n FROM picked GROUP BY endpoint_id) p
  WHERE e.id = p.endpoint_id
)
UPDATE deliveries d
SET state = 'open', attempts = attempts + 1, next_try = now() + interval '90 seconds'
FROM picked p
WHERE d.id = p.id
RETURNING d.id, d.event_id, d.endpoint_id, d.attempts;
```

Two small queries stand next to this one: every 10 seconds, one puts deliveries back whose 90 seconds are over, and one takes the test delivery for each paused endpoint that is due.

`tokens` is the number of calls that the endpoint may still get. It refills with time, up to one second's worth.

**Tried with one endpoint that has a million waiting deliveries, and 499 with 20 each.** Each round served 20 endpoints. After 25 rounds all 500 had their share, and the big one had got 10, like everybody else. Six senders at the same time took 1,000 deliveries, none of them twice, and never more than 10 for one endpoint.

The price is honest: the big customer waits. At 20 calls a second, a million events take 14 hours. The page shows the queue and the expected time.

## 8. Replay

A customer repaired a bug and wants yesterday's orders again.

1. They choose an endpoint, a time and types of events. The page shows how many events that is, and how long it will take.
2. A job copies the matching deliveries into the queue, 1,000 at a time, so that it can be stopped.
3. They are sent with lower priority. New events always go first.

**The trap is `webhook-id`.** Receivers use it to ignore repeats, so a replay with the old number may be ignored by exactly the system that needs it. The customer therefore chooses:

| Choice | `webhook-id` | When |
|---|---|---|
| Fill gaps (suggested) | The same as before | The endpoint was down. What arrived already is ignored |
| Process again | A new one | The endpoint said 200 and then lost the event |

The second choice shows a warning, because it can create an order twice.

## 9. Data

```mermaid
erDiagram
    endpoints ||--o{ deliveries : "waits for"
    events ||--o{ deliveries : "is sent as"
    events ||--o{ history : "was sent as"
    endpoints ||--o{ history : "got"
```

```sql
CREATE TABLE endpoints (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id  bigint NOT NULL,
  url          text NOT NULL,
  types        text[] NOT NULL,
  state        text NOT NULL DEFAULT 'active' CHECK (state IN ('active', 'paused', 'off')),
  paused_until timestamptz,
  failures     int NOT NULL DEFAULT 0,
  max_open     int NOT NULL DEFAULT 10,
  per_second   int NOT NULL DEFAULT 20,
  tokens       real NOT NULL DEFAULT 20,
  refilled_at  timestamptz NOT NULL DEFAULT now(),
  served_at    timestamptz NOT NULL DEFAULT 'epoch'
);

CREATE TABLE seen (
  customer_id     bigint NOT NULL,
  source          text NOT NULL,
  source_event_id text NOT NULL,
  event_id        uuid NOT NULL,
  received_on     date NOT NULL,
  PRIMARY KEY (customer_id, source, source_event_id)
);

CREATE TABLE events (
  id          uuid NOT NULL,
  received_on date NOT NULL,
  customer_id bigint NOT NULL,
  source      text NOT NULL,
  type        text NOT NULL,
  happened_at timestamptz,
  body        bytea NOT NULL,
  PRIMARY KEY (received_on, id)
) PARTITION BY RANGE (received_on);

CREATE TABLE deliveries (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  event_id    uuid NOT NULL,
  received_on date NOT NULL,
  endpoint_id bigint NOT NULL REFERENCES endpoints,
  webhook_id  text NOT NULL,
  state       text NOT NULL DEFAULT 'waiting' CHECK (state IN ('waiting', 'open')),
  priority    smallint NOT NULL DEFAULT 0,
  attempts    int NOT NULL DEFAULT 0,
  next_try    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX deliveries_due ON deliveries (endpoint_id, priority, next_try) WHERE state = 'waiting';
CREATE INDEX deliveries_open ON deliveries (endpoint_id, next_try) WHERE state = 'open';

CREATE TABLE history (
  delivery_id bigint NOT NULL,
  attempt     int NOT NULL,
  received_on date NOT NULL,
  event_id    uuid NOT NULL,
  endpoint_id bigint NOT NULL,
  customer_id bigint NOT NULL,
  at          timestamptz NOT NULL DEFAULT now(),
  status      int,
  error       text,
  took_ms     int NOT NULL,
  reply       text,
  result      text NOT NULL CHECK (result IN ('retry', 'delivered', 'failed')),
  PRIMARY KEY (received_on, delivery_id, attempt)
) PARTITION BY RANGE (received_on);
```

- **`deliveries` holds only unfinished work.** It stays small when things go well, so taking work stays fast. Finished ones are in `history`, one row for each attempt.
- **`events` and `history` have one partition a day.** After 30 days a whole partition is dropped, which takes a moment. Deleting 2 million rows a day would not.
- **`seen` cannot be split by day**, because its key must be unique over all days. Its old rows are deleted in small steps.
- **Only the first 1 KB of a reply is kept.** It helps to find the error, and it can contain personal data.

**Why bodies in Postgres and not in S3?** One write for each event costs about 5 US dollars for a million in S3, so 300 dollars a month here, before anything is stored. 240 GB of database disk is cheaper, and one transaction covers everything.

## 10. API

| Call | What it does |
|---|---|
| `POST /in/{source}/{address}` | Receives an event. 202 when stored, also for a repeat |
| `POST /endpoints` | Adds an endpoint, and returns its secret once |
| `PATCH /endpoints/{id}` | Changes address, types or limits, or switches it on and off |
| `POST /endpoints/{id}/test` | Sends an example event |
| `GET /events?type=orders/paid&from=...` | Lists events |
| `GET /events/{id}/attempts` | Shows each attempt with status, time and the start of the reply |
| `POST /replays` | Starts a replay. With `"dry_run": true` it only counts |
| `DELETE /replays/{id}` | Stops it |

What the customer's endpoint receives follows Standard Webhooks:

```http
POST /hooks/orders HTTP/1.1
content-type: application/json
webhook-id: msg_2KWPBgLlAfxdpx2AI54pPJ85f4W
webhook-timestamp: 1806300000
webhook-signature: v1,K5oZfzN95Z9UVu1EsfQmfVNQhnkZ2pj9o9NDN/H/pI4=
```

The signature covers number, time and body: `webhook-id.webhook-timestamp.body`. Libraries for checking it exist in many languages, so customers need not write their own.

## 11. Correctness

| Repeat or race | What makes it harmless |
|---|---|
| The source sends an event twice | The key of `seen`. The reply is 202 again |
| The receiver dies before replying | The source sends it again, and the key is there or not |
| Two senders look for work | `SKIP LOCKED` on endpoint and delivery |
| A sender dies during a call | The delivery is due again after 90 seconds |
| A sender comes back after its 90 seconds are over | It may only finish the attempt that it started. The number of the attempt must still be the same |
| The endpoint worked, but we did not hear | The event is sent again with the same `webhook-id` |

**Why not exactly once?** When the reply is lost, we cannot know whether the endpoint did its work. We can send again and risk a repeat, or stop and risk a loss. We repeat, and give the receiver a number to notice it.

**Why no order?** A failed event would stop all later ones. Instead, receivers compare the time inside the event, and ignore one that is older than what they have. If a customer really needs order, [section 16](#16-growing) says what it costs.

## 12. Capacity

| What | Result | How we know |
|---|---|---|
| Events that can be stored | 7,700 a second, 1 ms each | Measured with 4 KB bodies, on one machine with 4 cores, without network |
| Needed at the busiest time | 300 a second | Assumed |
| Taking work, with a million waiting | 8 ms | Measured |
| Deliveries at the busiest time | 390 a second | 300 × 1.3 |
| Open calls, if an endpoint needs 1 second | 390 | Calculated |
| Senders, with 200 open calls each | 3, one of them spare | Calculated |
| Bodies for 30 days | 240 GB | 2 million × 4 KB × 30 |

The database in the cloud has a second copy and a network, so it will be several times slower than measured. That still leaves room.

**Slow endpoints are the real limit.** If all of them need 10 seconds, the same traffic needs 3,900 open calls. The limit of 10 for each endpoint stops that at 5,000 for all 500, so the senders wait for network and never run out of memory.

## 13. Security

| Risk | Protection |
|---|---|
| A customer enters an address inside our network, to read internal services | All calls go through a proxy that refuses private addresses, after looking up the name. Senders have no other way out |
| The name changes to a private address after the check | The proxy connects to the address that it checked |
| A false event from outside | The source's signature, compared in constant time |
| An old event is recorded and sent again | The receiver refuses a time that is older than five minutes, where the source signs the time |
| A secret leaks | Two secrets can be valid at once, so it can be changed without a gap |
| Customer A asks for an event of customer B | The customer comes from the token and is part of each query. The reply is 404 |
| Our own staff read customers' orders | Bodies are hidden on our page. Showing one is logged |
| Secrets in the database | Encrypted with a key that the database does not have |

Only `https` addresses are allowed.

## 14. Failures and monitoring

| If this fails | What customers notice | Alarm |
|---|---|---|
| One endpoint | Only its owner: an e-mail after 1 hour, and when it is switched off | None for us |
| Many endpoints at once | Delays | Yes. Probably our proxy or network, not them |
| All senders | Delays | The oldest due delivery waits for more than 5 minutes |
| Postgres | The receiver replies 503, and sources try again | Down |
| The receiver, for more than 4 hours | **Lost events**, for a source such as Shopify | At once, day and night |
| A source changes its signature | Nothing arrives | The share of 401 rises, or a source is silent for longer than usual |

**The one number to watch** is the age of the oldest due delivery of each endpoint that is *active*. The length of the queue says little: a million events may be one customer's replay.

After a long failure, sources may have given up. The runbook then says how to fetch the missing time from each source's API. That is a job for each source, written before it is needed.

## 15. Decisions

| Decision | Instead of | Why | What it costs |
|---|---|---|---|
| Postgres as the queue | SQS or Kafka | Fair shares, pauses and replay need questions that a queue cannot answer. Event and delivery are stored together | We must watch the database more closely |
| Endpoint first, then delivery | Oldest first | One big customer cannot delay the others | A more difficult query |
| Standard Webhooks | Our own headers | Customers find ready libraries | We follow its rules |
| Body unchanged | One common format | Nothing gets lost, and adding a source takes a day | Customers handle each source's format |
| At least once, no order | Exactly once, in order | Honest, and one error does not stop the rest | Receivers must notice repeats |
| Build it | Buy Svix or Hookdeck | Only for learning, or if data must stay in the customer's cloud | **For most companies, buying is right** |

## 16. Growing

| When | Change |
|---|---|
| A customer needs order | Order for each key, such as the order number: the next event waits for the one before. One failure then stops that key for up to three days |
| Customers want another format | A mapping for each endpoint, with versions, tried on old events before it is switched on |
| More than about 2,000 events a second | Bodies to S3, several events in one write |
| More than about 2,000 endpoints with work at the same time | Groups of endpoints, with their own senders for each group |
| One customer is bigger than all others | Their own database and senders, the same program |
| Two regions | Receivers in both, each with its own database. An event stays where it arrived |

The numbers in the first column are guesses. Each needs a test before anyone plans with it.

## 17. Open questions

- **Which sources come first?** Each needs its own adapter, and its own way to fetch missed events.
- **May events leave the country?** That decides where the database is.
- **Who pays for a replay of ten million events?**
- **How long may bodies be kept?** They hold names and addresses. 30 days is a proposal.
