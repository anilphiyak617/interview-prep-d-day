# Chapter 1: CAP Theorem & Consistency Models

## What is CAP Theorem?
CAP stands for **Consistency**, **Availability**, and **Partition Tolerance**.
The theorem states that a distributed system can only deliver **two** of these three guarantees.

### 1. Consistency (C)
- Every read receives the most recent write or an error.
- All nodes see the same data at the same time.

### 2. Availability (A)
- Every request receives a (non-error) response, without the guarantee that it contains the most recent write.

### 3. Partition Tolerance (P)
- The system continues to operate despite an arbitrary number of messages being dropped or delayed by the network between nodes.

> **Note:** In a distributed system, **Partition Tolerance (P)** is generally mandatory (networks fail). Therefore, you must usually choose between **Consistency (CP)** and **Availability (AP)**.

---

## Trade-offs (CP vs AP)

### CP (Consistency + Partition Tolerance)
- **Behavior:** If a partition occurs, the system waits for data to sync or returns an error/timeout to ensure consistency. It sacrifices availability.
- **Use Cases:** Banking systems, Payment ledgers, Inventory management (where correctness > uptime).
- **Examples:** HBase, MongoDB, Redis (default), Zookeeper.

### AP (Availability + Partition Tolerance)
- **Behavior:** If a partition occurs, the system returns the most recent version of data it has, even if it might be stale. It sacrifices consistency for uptime.
- **Use Cases:** Social media feeds, Likes/Counters, DNS.
- **Examples:** Cassandra, DynamoDB, CouchDB.

---

## Consistency Models

1. **Strong Consistency:**
   - Data is instantly visible to all after a write.
   - Highest latency, lowest availability.
   - Example: SQL with ACID.

2. **Eventual Consistency:**
   - Data will replicate to all nodes *eventually*.
   - Low latency, high availability.
   - Example: DNS, Email.

3. **Causal Consistency:**
   - Preserves the order of causally related events.

---

## Practice: Distributed Counter / Like System
**Goal:** Design a scalable system to handle millions of likes/counts.

- **Choice:** Likely **AP** (Availability over Strong Consistency). It's okay if a "Like" count is off by a few seconds, but the button should always work.
