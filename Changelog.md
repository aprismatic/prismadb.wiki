### 16-04-2019
Database | Version
--- | ---
PostgreSQL | 0.3.1.13
* [NEW] `-CockroachMode` flag to enable CockroachDB compatibility mode for connecting to a CockroachDB server.

### 15-04-2019
Database | Version
--- | ---
MySQL | 0.3.1.49
SQL Server | 0.3.1.75
PostgreSQL | 0.3.1.12
* [NEW] Decimal datatype support.
* [NEW] Preliminary CockroachDB support.
* [FIX] AST `Eval()` always cast to int for comparison.
<br/>(https://github.com/bazzilic/PrismaDB-INTERNAL-DEV/issues/86)
* [FIX] Paillier encryption with denominator that is too large.
<br/>(https://github.com/bazzilic/PrismaDB-INTERNAL-DEV/issues/88)