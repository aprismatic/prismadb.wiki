### MySQL
```
CREATE TABLE table
    (create_definition,...)

create_definition:
    column column_definition

column_definition:
    data_type [encryption_option] [NOT NULL | NULL]
    [default_increment_option] [PRIMARY KEY]

encryption_option:
    ENCRYPTED [FOR (encryption_type,...)]

default_increment_option:
    DEFAULT default_value | AUTO_INCREMENT
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `data_type`, refer to [Data Types (MySQL)](Data-Types#mysql)
* `default_value` can be `CURRENT_TIMESTAMP`, or literal values defined at [Language Structure - Literal Values (MySQL)](Language-Structure#mysql)
* Encryption of columns with `default_value` is currently not supported.
* For more information on `encryption_type`, refer to [Encryption Schemes](Encryption-Schemes)
* If the optional `[FOR (encryption_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.
* Encryption of columns with primary key constraints are not supported.
* Encryption of auto incrementing columns are not supported.
* If an auto incrementing column is not defined, Prisma/DB will create an additional `PrismaDB_RowId` column which is not visible to the user for indexing purposes.
#### Examples
```
CREATE TABLE table1
(
    col1 INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    col2 INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH) NOT NULL,
    col3 INT NOT NULL,
    col4 VARCHAR(100) ENCRYPTED FOR(STORE, SEARCH),
    col5 VARCHAR(100) ENCRYPTED,
    col6 DATETIME ENCRYPTED DEFAULT CURRENT_TIMESTAMP,
    col7 ENUM('abc', 'def', 'ghi') ENCRYPTED FOR(STORE, SEARCH)
);
```
```
CREATE TABLE `table1`
(
    `col1` INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH),
    `col2` TEXT ENCRYPTED FOR(STORE),
    `col3` DOUBLE DEFAULT 0.0
);
```
---
### SQL Server
```
CREATE TABLE table
    (create_definition,...)

create_definition:
    column column_definition

column_definition:
    data_type [encryption_option] [NOT NULL | NULL]
    [default_increment_option] [PRIMARY KEY]

encryption_option:
    ENCRYPTED [FOR (encryption_type,...)]

default_increment_option:
    DEFAULT default_value | IDENTITY(1,1)
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `data_type`, refer to [Data Types (SQL Server)](Data-Types#sql-server)
* For more information on `default_value`, refer to [Language Structure - Literal Values (SQL Server)](Language-Structure#sql-server)
* Encryption of columns with `default_value` is currently not supported.
* For more information on `encryption_type`, refer to [Encryption Schemes](Encryption-Schemes)
* If the optional `[FOR (encryption_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.
* Currently, only `IDENTITY(1,1)` (seed of 1, increment by 1) incrementing property is supported. Future releases will support customizable seed and increment values.
* Encryption of columns with primary key constraints are not supported.
* Encryption of auto incrementing columns are not supported.
* If an auto incrementing column is not defined, Prisma/DB will create an additional `PrismaDB_RowId` column which is not visible to the user for indexing purposes.
#### Examples
```
CREATE TABLE Table1
(
    Col1 INT NOT NULL IDENTITY(1,1),
    Col2 INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH) NOT NULL,
    Col3 INT NOT NULL,
    Col4 VARCHAR(100) ENCRYPTED FOR(STORE, SEARCH),
    Col5 DATETIME ENCRYPTED
);
```
```
CREATE TABLE [Table1]
(
    [Col1] INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH),
    [Col2] TEXT ENCRYPTED FOR(STORE),
    [Col3] FLOAT DEFAULT 0.0
);
```
---
### PostgreSQL
```
CREATE TABLE table
    (create_definition,...)

create_definition:
    column column_definition

column_definition:
    data_type [encryption_option] [NOT NULL | NULL]
    [default_option] [PRIMARY KEY]

encryption_option:
    ENCRYPTED [FOR (encryption_type,...)]

default_increment_option:
    DEFAULT default_value
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `data_type`, refer to [Data Types (PostgreSQL)](Data-Types#postgresql)
* `default_value` can be `CURRENT_TIMESTAMP`, or literal values defined at [Language Structure - Literal Values (PostgreSQL)](Language-Structure#postgresql)
* Encryption of columns with `default_value` is currently not supported.
* For more information on `encryption_type`, refer to [Encryption Schemes](Encryption-Schemes)
* If the optional `[FOR (encryption_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.
* Encryption of columns with primary key constraints are not supported.
* Encryption of auto incrementing (`SERIAL`) columns are not supported.
* If an auto incrementing column is not defined, Prisma/DB will create an additional `PrismaDB_RowId` column which is not visible to the user for indexing purposes.
#### Examples
```
CREATE TABLE table1
(
    col1 SERIAL,
    col2 INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH) NOT NULL,
    col3 INT NOT NULL,
    col4 VARCHAR(100) ENCRYPTED FOR(STORE, SEARCH),
    col5 VARCHAR(100) ENCRYPTED
);
```
```
CREATE TABLE "table1"
(
    "col1" INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH),
    "col2" TEXT ENCRYPTED FOR(STORE),
    "col3" DOUBLE DEFAULT 0.0
);
```