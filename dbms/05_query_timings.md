# CP4 - Query Timings and Execution Plans

## Environment
- Database: PostgreSQL (prera_db)
- ORM: Prisma
- Measurement: EXPLAIN (ANALYZE, BUFFERS)
- All measurements are from actual database execution.

## Query Performance Results

| Query | Purpose | Execution Time | Plan File |
|---|---|---|---|
| R1_events | Approved events | 0.074 ms | plans/R1_events.txt |
| R2_event_count | Pending event count | 0.026 ms | plans/R2_event_count.txt |
| R3_event_lookup | Event by reference ID | 0.242 ms | plans/R3_event_lookup.txt |
| R4_admin_login | Admin email lookup | 0.312 ms | plans/R4_admin_login.txt |
| R5_applications | Pending applications | 0.014 ms | plans/R5_applications.txt |
| R6_application_count | Pending application count | 0.009 ms | plans/R6_application_count.txt |
| R7_application_lookup | Application by reference ID | 0.009 ms | plans/R7_application_lookup.txt |
| R8_total_events | Total events | 0.009 ms | plans/R8_total_events.txt |
| R9_total_applications | Total applications | 0.006 ms | plans/R9_total_applications.txt |
| R17_recent_events | 5 recent events | 0.168 ms | plans/R17_recent_events.txt |
| R18_recent_applications | 5 recent applications | 0.004 ms | plans/R18_recent_applications.txt |
| R19_admin_by_id | Admin ID lookup | 0.027 ms | plans/R19_admin_by_id.txt |

## Observations
- PostgreSQL execution plans were captured for event, application and admin read queries.
- The live Prisma schema uses quoted camelCase column names.
- Existing B-tree indexes support status, createdAt, referenceId and email lookups.
- PostgreSQL may prefer sequential scans for small tables.
- These timings are single-run measurements, not large-scale benchmarks.
- Write queries were not executed to avoid modifying application data.

## Conclusion
EXPLAIN ANALYZE was used to measure execution times and inspect query plans.
All recorded timings are directly backed by files in dbms/plans/.
