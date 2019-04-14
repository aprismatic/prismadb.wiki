ALTER TABLE queries are only supported for non-encrypted columns and nullability for encrypted columns, for security and access control reasons. To modify the encryption scheme of a column, use the [Native Commands - ENCRYPT](Native-Commands#encrypt) or [Native Commands - DECRYPT](Native-Commands#decrypt) commands.
### MySQL
```
ALTER TABLE table
    alter_specification

alter_specification:
    MODIFY COLUMN column column_definition
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE (MySQL)](CREATE-TABLE#mysql)
#### Examples
```
ALTER TABLE table1 MODIFY COLUMN
    col1 INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH) NOT NULL;
```
```
ALTER TABLE `table1` MODIFY COLUMN
    `col1` INT NULL;
```
---
### SQL Server
```
ALTER TABLE table
    alter_specification

alter_specification:
    ALTER COLUMN column column_definition
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE (SQL Server)](CREATE-TABLE#sql-server)
#### Examples
```
ALTER TABLE Table1 ALTER COLUMN
    Col1 INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH) NOT NULL;
```
```
ALTER TABLE [Table1] ALTER COLUMN
    [Col1] INT NULL;
```
---
### PostgreSQL
```
ALTER TABLE table
    alter_specification

alter_specification:
    ALTER COLUMN column
    [TYPE datatype]
    [ENCRYPTED [FOR (encryption_type,...)]]
    [, ALTER column (SET | DROP) NOT NULL]
    [, ALTER column (SET | DROP) DEFAULT [default_value]]
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `datatype`, `encryption_type` or `default_value`, refer to [Data Definition Statements - CREATE TABLE (PostgreSQL)](CREATE-TABLE#postgresql)
#### Examples
```
ALTER TABLE table1 ALTER COLUMN
    col1 TYPE INT ENCRYPTED FOR(MULTIPLICATION, ADDITION, SEARCH), ALTER col1 SET NOT NULL;
```