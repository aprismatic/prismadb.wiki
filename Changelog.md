### 05-06-2019
Database | Version
--- | ---
MySQL | 0.3.3.69
SQL Server | 0.3.3.94
PostgreSQL | 0.3.3.31
* [CHG] Deterministic searching using `Range` when available, resulting in exponentially faster `SELECT`s, with speed increases anywhere from 2x to 200x for compatible queries.
* [CHG] Multi-threaded encryption updates, resulting in speed increases of `UPDATE KEYS`, `ENCRYPT`, etc. commands up to 20x.

### 31-05-2019
Database | Version
--- | ---
MySQL | 0.3.3.64
SQL Server | 0.3.3.92
PostgreSQL | 0.3.3.28
* [CHG] New `RANGE` encryption, utilizing Order Preserving Encoding (OPE).
* [CHG] Full support for `MIN()` and `MAX()`.

### 19-05-2019
Database | Version
--- | ---
MySQL | 0.3.2.59
SQL Server | 0.3.2.85
PostgreSQL | 0.3.2.23
* [CHG] All returned data in result tables are either in `decimal` for floating point values and `long` for integer values.
* [CHG] Size of Docker images have been shrunk by about 80MB.

### 16-05-2019
Database | Version
--- | ---
MySQL | 0.3.1.58
SQL Server | 0.3.1.84
PostgreSQL | 0.3.1.22
* [FIX] NULL exception when performing complex computations over multiple threads.

### 15-05-2019
Database | Version
--- | ---
MySQL | 0.3.1.57
SQL Server | 0.3.1.83
PostgreSQL | 0.3.1.21
* [FIX] Overflow issue when returning result after a large number of homomorphic computations.

### 12-05-2019
Database | Version
--- | ---
MySQL | 0.3.1.56
SQL Server | 0.3.1.82
PostgreSQL | 0.3.1.20
* [CHG] More descriptive error messages for `LINREG()`.

### 09-05-2019
Database | Version
--- | ---
MySQL | 0.3.1.55
SQL Server | 0.3.1.81
PostgreSQL | 0.3.1.19
* [NEW] Multiple table support for `LINREG()`.
* [CHG] Internal structure of `FROM`.

### 07-05-2019
Database | Version
--- | ---
MySQL | 0.3.1.54
SQL Server | 0.3.1.80
PostgreSQL | 0.3.1.18
* [FIX] Fix support for `NULL`s in intermediate queries.

### 03-05-2019
Database | Version
--- | ---
MySQL | 0.3.1.53
SQL Server | 0.3.1.79
PostgreSQL | 0.3.1.17
* [CHG] Faster TCP connectivity with clients, especially MySQL and PostgreSQL.

### 30-04-2019
Database | Version
--- | ---
MySQL | 0.3.1.52
SQL Server | 0.3.1.78
PostgreSQL | 0.3.1.16
* [CHG] Increased precision for `LINREG()`.

### 30-04-2019
Database | Version
--- | ---
MySQL | 0.3.1.51
SQL Server | 0.3.1.77
PostgreSQL | 0.3.1.15
* [NEW] Initial support for `MIN()`, `MAX()` and `LINREG()`.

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