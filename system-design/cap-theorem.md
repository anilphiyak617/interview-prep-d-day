Current time (IST): 6:30 AM

========================
CAP THEOREM - QUICK NOTES
========================

1) Consistency (C)
- Every read returns the latest write (no stale data)

Example:
- Bank balance / seat booking: after update, everyone must see same latest value


2) Availability (A)
- Every request receives a response (success or failure), even if some nodes are down

Key point:
- System should keep responding instead of hanging


3) Partition Tolerance (P)
- System continues to operate even if network communication breaks between servers/regions

Partition = servers are UP, but cannot talk due to network failure/timeouts


-----------------------------------------
WHY PARTITION TOLERANCE (P) IS "MANDATORY"
-----------------------------------------
- In real distributed systems, network failures WILL happen:
  - packet loss
  - timeouts
  - region link failure
  - AZ connectivity issues
So P is not really optional at big scale.

CAP says:
- When a partition happens, you must choose between C and A.


===========================================
CAP DIAGRAMS (INTERVIEW FRIENDLY ASCII)
===========================================

A) Normal state (No partition)
Client
  |
  v
+---------+        +---------+
| Server A| <----> | Server B|
+---------+        +---------+
Both sync normally -> you can get good C and A.


B) Partition occurs (Network break)
            Network Partition
+---------+      XXXXXX      +---------+
| Server A|  <----------->   | Server B|
+---------+                  +---------+

Both servers are running ✅
But cannot communicate ❌


=================================================
WHY "CONSISTENCY vs AVAILABILITY" TRADE-OFF HAPPENS
=================================================
During partition, Server A and Server B cannot agree on "latest state".

So system must pick:

---------------------------------
Option 1: CP (Consistency + P)
---------------------------------
- Prefer correctness (latest data)
- Block / reject requests if cannot confirm the latest state

Example features:
- Payments
- Booking seats
- Money transfer

CP behavior:
Client (West) -> Server B (West)
                    |
                    v
              Needs latest from A (East)
                    |
                    v
              Can't reach A ❌
              => BLOCK / ERROR ✅  (to avoid stale)

Result:
- Correct data ✅
- Not always available ❌


---------------------------------
Option 2: AP (Availability + P)
---------------------------------
- Prefer always responding
- Return best local data even if it might be stale

Example features:
- Social feed
- Profile bio
- Like count
- View count

AP behavior:
Client (West) -> Server B (West)
                    |
                    v
              Can't reach A ❌
              => STILL RESPOND ✅ (may be stale)

Later when partition heals:
- background sync
- reconciliation (merge / last-write-wins / conflict rules)

Result:
- Always responds ✅
- Might serve stale data ❌


=============================
REAL INTERVIEW EXAMPLE (CHAT)
=============================
Scenario:
- User profile bio stored in Europe-East
- User opens profile in Europe-West
- Link between East <-> West breaks

If CP:
- Block/fail profile fetch to avoid stale info

If AP:
- Serve cached/replicated profile data (might be old)


====================
COMMON MISTAKES
====================
- Thinking "Partition tolerance = reconciliation"
  -> P = survive communication failure (reconciliation is a strategy after)

- Saying "CAP means choose only 2 always"
  -> Correct: trade-off matters DURING a partition

- Mixing CAP consistency with DB constraints
  -> CAP consistency = linearizable latest-read

- Not giving product examples:
  -> Banking => CP
  -> Feed/Profile => AP


==============================
HOW TO ANSWER IN INTERVIEW
==============================
Use this template:

- Partition = network break between servers (nodes alive but cannot talk)
- At scale, P is unavoidable
- During partition:
  - CP: block -> correctness
  - AP: respond -> possible staleness
- Choose based on feature criticality:
  - payments/booking -> CP
  - feed/profile/likes -> AP


==========================
INTERVIEWER-READY SUMMARY
==========================
Partition tolerance means the system keeps working even if parts of the network split.
During that split, you must choose:
- Consistency (block to avoid stale data)
OR
- Availability (respond even if stale)
Payments usually need CP, social apps usually choose AP.
