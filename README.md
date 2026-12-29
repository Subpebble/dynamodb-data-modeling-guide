# DynamoDB Data Modeling — Single Table, and the Hot-Partition Trap

[![DynamoDB](https://img.shields.io/badge/AWS-DynamoDB-4053D6?logo=amazondynamodb&logoColor=white)](https://aws.amazon.com/dynamodb/)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](dynamodb_single_table.py)
[![Type](https://img.shields.io/badge/type-mini--research-blue)](.)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](.)

> **TL;DR** — DynamoDB doesn't care about your entities; it cares about your
> *access patterns* (the exact questions your app will ask). Design one table
> so each question is answered by one query, and you get single-digit
> millisecond reads at almost any scale. But the same key design hides a
> trap, measured in this repo: with realistic "celebrity" traffic skew
> (Zipf α = 1.0, 10,000 users, 20,000 writes/sec), the single most popular
> user alone generates **2,043 writes/sec against a per-partition limit of
> ~1,000** — over half their writes throttle while the rest of the table
> idles. Worse, the classic `STATUS#PENDING` index key sends **all 20,000
> writes/sec to one partition (20× the limit)**. The fix is write-sharding,
> and its price is exact: 10 shards cut the hottest partition to
> **204/sec**, but reading one user becomes **10 queries** instead of 1.

![Architecture](architecture.svg)

---

## 1. The question

Two questions, really:

1. How do you model users, orders, line items, and invoices in DynamoDB so
   every screen of the app is **one query** — no joins, no scans?
2. Where does that design break first as traffic grows and gets uneven?

## 2. Background, in plain words

Imagine a warehouse where every box must be shelved by a label you choose in
advance. You can't wander the aisles looking for things (that's a `Scan()`,
and you pay for every box you walk past). You can only walk straight to a
shelf and take boxes in label order (that's a `Query()`).

So the whole design game is choosing labels — keys — such that everything
you'll ever want to fetch together sits on the same shelf, in the right
order:

| Piece | Job | In this guide |
|---|---|---|
| **PK (partition key)** | Which shelf — groups items queried together | `USER#42` holds the profile *and* all their orders |
| **SK (sort key)** | Order on the shelf + what the item is | `ORDER#2026-10#ord-123` — type, date, id in one string |
| **Attribute overloading** | Many entity shapes, one table | Profile, order, line item share `PK`/`SK`, carry different fields |
| **GSI (global secondary index)** | A second shelving of the same boxes, by a different label | `GSI1` flips the keys: "all orders by status" |
| **Sparse index** | Only boxes with the second label appear there | Shipped orders drop the status label → invisible to "pending" |
| **Hot partition** | One shelf everyone wants at once | `STATUS#PENDING` — see §5 |

The trap in §5 exists because a shelf (partition) has a speed limit —
roughly **1,000 write units/sec and 3,000 read units/sec per partition** —
no matter how large the table's total capacity is. Total capacity is the
warehouse; the limit that bites is per shelf.

## 3. Design workflow — patterns first, schema last

```
1. Write down every access pattern ("get user", "list orders by user", ...)
   │
2. For each pattern, sketch the PK + SK that answers it in ONE query
   │
3. Merge: overload one table's PK/SK so every pattern is covered
   │
4. Whatever a pattern can't reach on the base keys → add a GSI
   │
5. Stress the keys: what if traffic is skewed? (the study in §5)
   │
6. Size it: on-demand for spiky, provisioned + autoscaling for steady
```

Skip step 1 and you'll model a relational schema in DynamoDB, then wonder
why everything needs a `Scan()`. Skip step 5 and it works beautifully —
until one user gets famous.

### The access pattern table (the actual design)

| # | Access pattern | Key used | Expression |
|---|---|---|---|
| 1 | Get user profile | Base | `PK = USER#42`, `SK = PROFILE` |
| 2 | List a user's orders (newest first) | Base | `PK = USER#42`, `SK BEGINS_WITH ORDER#` |
| 3 | Get one order with its line items | Base | `PK = USER#42`, `SK BEGINS_WITH ORDER#2026-10#ord-123` |
| 4 | List *all* pending orders (any user) | GSI1 | `GSI1PK = STATUS#PENDING` |
| 5 | Orders placed in October 2026 by a user | Base | `PK = USER#42`, `SK BETWEEN ORDER#2026-10 AND ORDER#2026-10￿` |
| 6 | Get an invoice by its id | Base | `PK = INVOICE#inv-9`, `SK = INVOICE#inv-9` |

Pattern 4 is why the GSI exists: no base-key query can reach "all pending
orders" without scanning. The inverted index (`GSI1PK = status`,
`GSI1SK = SK` — the order's own sort key, e.g. `ORDER#2026-10#ord-123`, so pending orders list in month and order-id order) makes it a single query — and, as §5.3 shows, a
single point of heat.

### Single table vs one table per entity

| | One table per entity (RDBMS habit) | Single table |
|---|---|---|
| Queries per screen | N (one per table) + application joins | 1 (everything adjacent in the partition) |
| Latency | Adds up with every round trip | One partition hit, single-digit ms |
| New access pattern | New query | Maybe a new GSI — or a key you already have |
| Mental cost | Low at first, painful forever | High up front (think in queries, not tables) |
| Throughput cost | Each table needs its own capacity | Shared capacity, but hot partitions bite harder |

**Rule of thumb:** if two entities are fetched in the same request, they
belong in the same partition. DynamoDB stores data the way you *read* it,
not the way the real world is shaped.

### Key-building blocks you'll reuse everywhere

| Block | Shape | Example |
|---|---|---|
| **Entity prefix** | `ENTITY#id` | `USER#42`, `ORDER#ord-123` |
| **Hierarchical SK** | `PARENT#id#CHILD#id` | `ORDER#ord-123#ITEM#sku-7` |
| **Date bucket** | `YYYY-MM#` prefix in SK | `ORDER#2026-10#ord-123` — enables `BETWEEN` |
| **Status in GSI** | `STATUS#VALUE` as `GSI1PK` | `STATUS#PENDING` → all pending in one query (shard it — §5.3) |
| **Write shard suffix** | `ENTITY#id#<0..N-1>` | `USER#42#7` — spreads a hot key over N partitions |
| **Materialized count** | Counter attribute on the parent | `order_count` on the profile, updated with `ADD` — never `Scan()` to count |

## 4. Method (hot-partition study)

[`dynamodb_single_table.py --simulate`](dynamodb_single_table.py) models
write traffic analytically — no AWS account needed:

- 10,000 users, 20,000 writes/sec total, per-partition limit 1,000 WCU/sec.
- User popularity follows a **Zipf curve** with exponent α: α = 0 means
  everyone is equal; α = 1 means the #1 user gets ~2× the #2 user and
  ~100× the #100 user — the classic shape of real popularity (followers,
  product sales, page views). We sweep α ∈ {0, 0.8, 1.0, 1.2}.
- Then we apply the standard remedy, **write sharding** (append a random
  shard suffix to the key), and count its read-side cost in queries.
- Finally, the same arithmetic on the `STATUS#PENDING` GSI key.

## 5. Findings

### 5.1 Skew, not volume, creates hot partitions

| Popularity skew α | Top user | Top 10 users | Top-user writes throttled |
|---:|---:|---:|---:|
| 0 (uniform) | 2/sec | 20/sec (0.1%) | 0 |
| 0.8 | 738/sec | 2,630/sec (13.2%) | 0 |
| 1.0 | **2,043/sec** | 5,985/sec (29.9%) | **1,043/sec** |
| 1.2 | **4,167/sec** | 10,284/sec (51.4%) | **3,167/sec** |

At α = 1.0 the table has capacity to spare (20,000 writes/sec spread over
10,000 users averages 2/sec each), yet the top user's partition is at
**2× its limit** and ~51% of their writes throttle. Buying more total
capacity does nothing — the bottleneck is one shelf. This is why "it worked
in load testing" (uniform synthetic users) and "it throttles in production"
(real skewed users) are both true.

### 5.2 Write sharding works, and the price is countable

Splitting the hot key into N shards (`USER#42#0` … `USER#42#9`, chosen at
random per write) divides the heat by N — and multiplies the read cost by N,
because "list this user's orders" must now query every shard and merge
(scatter-gather):

| Shards | Hottest partition | Reading one user |
|---:|---:|---:|
| 1 | 2,043/sec (throttled) | 1 query |
| 2 | 1,022/sec (still throttled) | 2 queries |
| 5 | 409/sec | 5 queries |
| 10 | 204/sec | 10 queries |
| 20 | 102/sec | 20 queries |

Note the non-obvious row: 2 shards *sounds* like a fix and isn't — 1,022 is
still over the limit. Size shards from the measured peak, with headroom,
not from vibes. (In production, DynamoDB's adaptive capacity also rebalances
some heat automatically over minutes; sharding is for peaks that are
structural, not momentary.)

### 5.3 The status GSI is the hottest key in the design

Every new order is `PENDING`, so the elegant one-query index from pattern 4
receives **every write in the system on one GSI partition**:

| Status buckets | Per-partition writes | Listing pending orders |
|---:|---:|---:|
| 1 (`STATUS#PENDING`) | 20,000/sec — **20× limit** | 1 query |
| 10 | 2,000/sec — throttled | 10 queries |
| 20 | 1,000/sec — at the limit | 20 queries |
| 40 | 500/sec | 40 queries |

The key that makes reads easy is the key that makes writes hot. Any
low-cardinality GSI partition key (status, country, category, "type") has
this shape: few distinct values means few partitions carrying all the
traffic. Shard it (`STATUS#PENDING#<0..39>`) and pay scatter-gather on the
admin screen, which is read rarely — the right side to pay on.

## 6. Code

[`dynamodb_single_table.py`](dynamodb_single_table.py) — the full design,
runnable locally with no AWS credentials:

```bash
python dynamodb_single_table.py              # 6 access patterns, 6 queries, 0 scans
python dynamodb_single_table.py --simulate   # the hot-partition study above
```

```python
from dynamodb_single_table import ShopStore

store = ShopStore()                      # in-memory; swap for boto3 Table in prod
store.seed()                             # user, 3 orders, 6 line items

profile = store.get_user_profile("u-42")               # pattern 1
orders  = store.list_user_orders("u-42")               # pattern 2 (newest first)
detail  = store.get_order("u-42", "ord-123")           # pattern 3 (order + items)
pending = store.list_orders_by_status("PENDING")       # pattern 4 (via GSI1)
```

Each method's docstring shows the real boto3 `Table.query` equivalent.

## 7. Best practices

- **Write the access patterns first. Always.** The schema is the *output*
  of that list, not an input.
- **Load-test with skew, not uniformity.** Uniform test users hide hot
  partitions completely (§5.1). Use a Zipf distribution for anything
  user- or product-shaped.
- **Audit every GSI key for cardinality.** If a GSI partition key has few
  distinct values, it will be hot. Shard it from day one; retrofitting
  shards means migrating keys.
- **Size shards from the peak.** `shards ≥ peak_rate / (limit × headroom)`.
  §5.2: 2 shards failed, 5 worked — the difference is arithmetic, not taste.
- **Pay on the rare side.** Sharding taxes reads; put that tax on admin /
  batch reads, not on the hot user-facing path, whenever you can choose.
- **Never `Scan()` to count or list.** Materialize counters with `ADD`;
  design a key for every list you show.

## 8. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Throttling while total capacity looks idle | Hot partition (skewed user or low-cardinality GSI key) | §5: shard the hot key; check CloudWatch `ConsumedWriteCapacityUnits` per key via Contributor Insights |
| "I'll just Scan, the table is small" | Table stopped being small | Design a key/GSI for the pattern; scans bill for every item read |
| GSI write cost exploding | GSI on every pattern, incl. rare ones | Index only patterns that matter; a targeted partition query can beat a GSI |
| Two writers clobber each other | Update without condition | `ConditionExpression` as optimistic lock on anything that matters |
| Sessions/carts live forever | No TTL | Set `ttl`; DynamoDB deletes expired items for free |
| Timestamps as bare SK | `1699999999` tells a query nothing | Entity type + date bucket in the key: `ORDER#2026-10#ord-123` |

## 9. Limitations

- **Analytical model, not a live benchmark.** The study computes expected
  rates from the Zipf curve against the documented per-partition limits; it
  doesn't measure a real table. Adaptive capacity, burst capacity, and
  on-demand mode soften real throttling versus this worst-case arithmetic.
- **Writes only.** Read hot partitions (3,000 RCU/sec per partition) follow
  the same shape; a viral item read by everyone is the read-side twin.
- **Item-size effects ignored.** Capacity units scale with item size
  (1 WCU = 1 KB/sec); large items lower the effective per-partition rate.
- **Single-table is not always right.** Teams with independent scaling,
  strict isolation, or genuinely unknown access patterns may be better
  served by multiple tables. The pattern list decides.

## 10. References

- AWS Documentation — *Best practices for designing and using partition keys
  effectively*; *Partition throughput limits* (1,000 WCU / 3,000 RCU per
  partition); *Write sharding* guidance for hot partitions.
- AWS Documentation — *Adaptive capacity* and *Contributor Insights* for
  DynamoDB (finding hot keys in production).
- DeBrie, A. — *The DynamoDB Book* (single-table design methodology).
- Zipf, G. K. (1949). *Human Behavior and the Principle of Least Effort.*
  — the popularity curve used in §4.
