# CP4 - Query Timings and Execution Plans

## Environment
- Database: PostgreSQL (prera_db)
- ORM: Prisma
- Measurement: EXPLAIN (ANALYZE, BUFFERS)
- All measurements are from actual database execution.

## Query Performance Results

The existing result is one measured run. The remaining run columns are marked
`Not measured` until a local PostgreSQL instance is available and each query is
executed three times.

| Query | Type | What it does | Run 1 (ms) | Run 2 (ms) | Run 3 (ms) | Average (ms) | Scan type |
|---|---|---|---:|---:|---:|---:|---|
| R1 | READ | Approved event listing | 0.074 | Not measured | Not measured | 0.074 | Index Scan |
| R2 | READ | Pending event count | 0.026 | Not measured | Not measured | 0.026 | Index Only Scan |
| R3 | READ | Event lookup by reference ID | 0.242 | Not measured | Not measured | 0.242 | Index Scan |
| R4 | READ | Admin login by email | 0.312 | Not measured | Not measured | 0.312 | Index Scan |
| R5 | READ | Pending application listing | 0.014 | Not measured | Not measured | 0.014 | Index Scan |
| R6 | READ | Pending application count | 0.009 | Not measured | Not measured | 0.009 | Index Only Scan |
| R7 | READ | Application lookup by reference ID | 0.009 | Not measured | Not measured | 0.009 | Index Scan |
| R8 | READ | Total event count | 0.009 | Not measured | Not measured | 0.009 | Seq Scan |
| R9 | READ | Total application count | 0.006 | Not measured | Not measured | 0.006 | Seq Scan |
| R10 | READ | Pending event count | Not measured | Not measured | Not measured | — | — |
| R11 | READ | Pending application count | Not measured | Not measured | Not measured | — | — |
| R12 | READ | Approved event count | Not measured | Not measured | Not measured | — | — |
| R13 | READ | Approved application count | Not measured | Not measured | Not measured | — | — |
| R14 | READ | Event submissions under review | Not measured | Not measured | Not measured | — | — |
| R15 | READ | Applications under review | Not measured | Not measured | Not measured | — | — |
| R16 | READ | Shortlisted applications | Not measured | Not measured | Not measured | — | — |
| R17 | READ | Five recent events | 0.168 | Not measured | Not measured | 0.168 | Index Scan |
| R18 | READ | Five recent applications | 0.004 | Not measured | Not measured | 0.004 | Index Scan |
| R19 | READ | Admin lookup by ID | 0.027 | Not measured | Not measured | 0.027 | Index Scan |
| R20 | READ | Admin lookup by email | Not measured | Not measured | Not measured | — | — |
| R21 | READ | Approved public feedback | Not measured | Not measured | Not measured | — | — |
| R22 | READ | Filtered feedback listing | Not measured | Not measured | Not measured | — | — |
| R23 | READ | Filtered feedback count | Not measured | Not measured | Not measured | — | — |
| R24 | READ | Feedback lookup by ID | Not measured | Not measured | Not measured | — | — |
| W1 | WRITE | Create event submission | Not measured | Not measured | Not measured | — | — |
| W2 | WRITE | Update event status | Not measured | Not measured | Not measured | — | — |
| W3 | WRITE | Delete event | Not measured | Not measured | Not measured | — | — |
| W4 | WRITE | Create application | Not measured | Not measured | Not measured | — | — |
| W5 | WRITE | Update application status | Not measured | Not measured | Not measured | — | — |
| W6 | WRITE | Delete application | Not measured | Not measured | Not measured | — | — |
| W7 | WRITE | Update admin | Not measured | Not measured | Not measured | — | — |
| W8 | WRITE | Create admin | Not measured | Not measured | Not measured | — | — |
| W9 | WRITE | Create feedback | Not measured | Not measured | Not measured | — | — |
| W10 | WRITE | Update feedback status | Not measured | Not measured | Not measured | — | — |
| W11 | WRITE | Delete feedback | Not measured | Not measured | Not measured | — | — |

## Observations
- PostgreSQL execution plans were captured for event, application and admin read queries.
- The live Prisma schema uses quoted camelCase column names.
- Existing B-tree indexes support status, createdAt, referenceId and email lookups.
- PostgreSQL may prefer sequential scans for small tables.
- These timings are single-run measurements, not large-scale benchmarks.
- Write queries were not executed to avoid modifying application data.

## Conclusion
EXPLAIN ANALYZE was used to measure execution times and inspect query plans.
Recorded timings for the 12 completed reads are directly backed by files in
`dbms/plans/`. The remaining rows are intentionally marked as not measured rather
than estimated or fabricated.
