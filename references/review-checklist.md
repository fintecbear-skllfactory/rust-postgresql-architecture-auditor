# Architecture review checklist

Apply the security and evidence boundaries in SKILL.md before using this checklist. Use reviewed source as evidence throughout.

- **Identity and authorization.** Trace trusted identity and tenant membership through routes, background consumers and database operations. Check object and action authorization before side effects. Trace tenant identity separately from request data.
- **PostgreSQL tenant isolation.** Review runtime role membership, table ownership, BYPASSRLS, RLS enforcement, and visibility and write policies. Check tenant predicates, keys and foreign keys, including joins and projections. With a pool, keep tenant context transaction-local on the same connection.
- **Consistency and concurrency.** Identify invariants, write boundaries, rollback and error paths. Check the effect of overlapping requests, missing rows, failed second writes, duplicate keys and repeated events. Verify affected-row counts and distinguish safe whole-transaction retries from unrelated failures.
- **SQL and connection handling.** Review parameter binding, connection acquisition and return, pool limits, cancellation, timeout and error handling. Trace the number of statements from the request path and flag queries executed once per returned row. Label performance estimates and unmeasured latency separately.
- **Migration safety.** Review forward and rollback paths on populated schemas. Check compatible deployment ordering, value preservation, migration role visibility, write exclusion and the recovery plan when reversal is unavailable.
- **Findings.** Give the invariant, severity, repository path and line, source evidence, impact, minimal correction and a proposed regression assertion. Label observed test outcomes separately. Keep proposed checks defensive and use isolated synthetic data with explicit authorization.
