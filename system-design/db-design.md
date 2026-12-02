# DB Design

## Relational DB

### ACID consistency
Ensures DB transactions are processed reliably and maintain data integrity

Properties of a transaction:
- Atomicity: If any single step fails, the entire transaction rolls back to its original state.
- Consistency: Ensures valid state, strictly obeying all defined rules, constraints, cascades, and primary/foreign keys. If a transaction violates a rule, it is rejected.
- Isolation: Guarantees that concurrent transactions execute independently without interfering with each other's intermediate data.
- Durability: Ensures that once a transaction is officially committed, its changes are permanent.

### EVENTUAL Consistency
It guarantees that all replicas will converge to the same final value once writes stop. This model suits applications that do not require strict ordering or immediate access to the latest write. Until convergence, replicas may return stale or differing data. Eventual consistency enables high availability.

### Concurrency

Suppose 1 users attempt to withdraw from its mobile app and web app at the same time.
Behind the scenes, we must update the user's balance being aware that the 2 transactions may produce a race condition.
Options:
1. Pessimistic locking: `SELECT ... FOR UPDATE` takes the write lock at read time, so B waits at its SELECT.
2. Optimistic locking: add a version column, then run `UPDATE ... SET bal=?, version=version+1 WHERE id=1 AND version=?`. If 0 rows are affected, someone else won, so re-read and retry.

### Deadlocks
Suppose A locks row 1 and wants row 2, while B locks row 2 and wants row 1. The engine’s deadlock detector notices the cycle and aborts one transaction, which gets an error. The other proceeds. Applications should retry on deadlock errors. Locking rows in a consistent order makes deadlocks rarer.

## NON-Relational DB

### Types
- Key-value store: Amazon DynamoDB, Redis, and Memcached
- Document: MongoDB, Google Cloud Firestore.
- Column-oriented: SnowflakeAmazon, Redshift and Google BigQuery
    - Use cases: Ideal for analytics and data warehousing
- Graph: Neo4j, OrientDB, and InfiniteGraph.
    - Use cases: Commonly used in social networks and recommendation systems.

## Relational vs Non-Relational Databases

### Comparison

| Dimension | Relational (SQL) | Non-relational (NoSQL) |
|---|---|---|
| **Data model** | Tables with rows and columns, and a fixed schema | Documents, key-value pairs, wide columns, or graphs, with a flexible or no schema |
| **Best when data is…** | Highly structured, with well-defined relationships | Semi-structured or unstructured, or changes shape often |
| **Consistency** | Strong ACID transactions | Often eventual consistency (BASE). Many now offer tunable or ACID options |
| **Relationships** | Native joins and foreign keys | Data is denormalized or embedded. Joins are limited, except in graph DBs |
| **Scaling** | Mostly vertical. Horizontal scaling needs sharding or a distributed SQL engine | Built for horizontal scale-out across nodes |
| **Query capability** | Rich, standardized SQL. Strong for ad-hoc queries and aggregations | Query language varies by product. Optimized for known access patterns |
| **Schema changes** | Need migrations, which can be costly on large tables | Easy, since fields can be added per record |
| **Write throughput** | Good, but limited by transactional overhead | Very high, especially key-value and wide-column stores |
| **Read latency at scale** | Good with indexing and tuning | Very low for key-based lookups |
| **Data integrity** | Enforced by the DB through constraints, types, and FKs | Mostly enforced in application code |
| **Maturity / tooling** | Very mature, with broad BI and reporting support | Mature but fragmented, and tooling differs per engine |
| **Examples** | PostgreSQL, MySQL, SQL Server, Oracle, CockroachDB | MongoDB, DynamoDB, Cassandra, Redis, Neo4j, Couchbase |

## Sample Use Cases

| Use case | Recommended | Why |
|---|---|---|
| Banking, payments, ledgers | **Relational** | Strict ACID transactions, and money must never be lost or double-counted |
| E-commerce orders and inventory | **Relational** | Multi-table transactions (order + stock + payment) and integrity constraints |
| ERP / CRM / HR systems | **Relational** | Complex relationships, reporting, and stable schemas |
| BI, reporting, analytics on structured data | **Relational** (or a columnar warehouse) | Ad-hoc SQL, joins, and aggregations |
| Booking and reservation systems | **Relational** | Concurrency control prevents double-booking |
| Product catalogs with varying attributes | **Document** (MongoDB) | Each product can have different fields without schema changes |
| Content management, blogs, user profiles | **Document** | Nested, flexible records that are read as a whole |
| Caching, sessions, leaderboards | **Key-value** (Redis) | Sub-millisecond lookups and in-memory speed |
| Shopping carts at massive scale | **Key-value** (DynamoDB) | Simple access by key and elastic scale |
| IoT telemetry, logs, time-series events | **Wide-column** (Cassandra) or a time-series DB | Huge write volume, append-heavy, partitioned by time or device |
| Messaging and chat history | **Wide-column** | High write throughput with predictable query patterns |
| Social networks, recommendations, fraud rings | **Graph** (Neo4j) | Traversing many-hop relationships is fast |
| Real-time mobile app sync / offline-first | **Document** (Couchbase, Firestore) | Built-in sync and flexible JSON |
| Full-text search | **Search engine** (Elasticsearch, OpenSearch) | Inverted indexes, relevance ranking |

## Quick Decision Rules

- **Go relational** if you need transactions across multiple entities, strong integrity, complex joins, or flexible ad-hoc reporting.
- **Go NoSQL** if you know your access patterns up front, need horizontal scale or very high write throughput, or your data shape varies a lot.
- **Polyglot persistence is common.** For example, you might use PostgreSQL as the source of truth, Redis for caching, and Elasticsearch for search.

## Replication modes

- Single leader (primary-secondary) replication. There are three main methods for implementing primary-secondary replication:
  - Statement-based replication 
  - Write-ahead log (WAL) shipping 
  - Logical (row-b[customer-relationship-management-v4-internal.yml](../../../../sysco/bids/customer-relationship-management-v4-internal.yml)ased) replication
- Multi-leader replication
- Peer-to-peer (leaderless) replication

## Sharding modes

- Vertical sharding: Involves moving specific tables or columns to different database instances or physical servers.
- Horizontal sharding: Divides a table row-wise into multiple smaller tables. Each partition is called a shard. There are two primary strategies:
  - Key-range-based sharding 
  - Hash-based sharding