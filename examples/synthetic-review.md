# Synthetic service review

Consider a service that accepts an authenticated tenant's inventory reservation. Tenants A and B have different balances. The example uses invented identifiers.

## Schema and row visibility

    CREATE TABLE inventory_balance (
        tenant_id uuid NOT NULL,
        item_id uuid NOT NULL,
        available bigint NOT NULL CHECK (available >= 0),
        PRIMARY KEY (tenant_id, item_id)
    );

    ALTER TABLE inventory_balance ENABLE ROW LEVEL SECURITY;
    ALTER TABLE inventory_balance FORCE ROW LEVEL SECURITY;

    CREATE POLICY tenant_balance ON inventory_balance
    USING (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid)
    WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid);

In the service, begin a transaction, derive the tenant from trusted membership, and use a parameterized transaction-local setting. Set it before any tenant query. The runtime role must not own this table or have BYPASSRLS. RLS is layered with authorization and safe SQL construction.

## Race example

Two requests can both see an available balance of five and both attempt to reserve four. Replacing the read-then-write decision with an atomic guarded update expresses the required invariant.

    UPDATE inventory_balance
    SET available = available - $3
    WHERE tenant_id = $1 AND item_id = $2
      AND $3 > 0 AND available >= $3
    RETURNING available;

Treat zero returned rows as unavailable or unauthorized according to the use-case contract. A separate tenant-scoped idempotency record, claimed in the same transaction, must bind the request hash and stored outcome. A duplicate committed request returns the prior outcome.

## Regression exercise

- Tenant B requesting tenant A's item sees no row.
- Two concurrent reservations of four against five produce one success and one rejection, with one unit remaining.
- Ten concurrent identical idempotency keys result in one domain mutation.
- Rollback leaves inventory and the operation record consistent. A committed request retried after a response timeout returns the stored outcome.
- Use an isolated query plan for the composite tenant/item predicate and measure lock wait and response latency at representative concurrency.

Report the failing invariant, exact query or handler, reproduction, and minimal remedy. An arbitrary SQL execution path must be reviewed independently of RLS.
