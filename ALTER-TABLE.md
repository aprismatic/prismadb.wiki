ALTER TABLE queries are only supported for non-encrypted columns for security and access control reasons. To modify an encrypted column, use the [Native Commands - ENCRYPT](Native-Commands#encrypt) or [Native Commands - DECRYPT](Native-Commands#decrypt) commands.
### MySQL
```
ALTER TABLE table
    alter_specification

alter_specification:
    MODIFY COLUMN column column_definition
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE Syntax (MySQL)](Data-Definition-Statements#mysql)

### SQL Server
```
ALTER TABLE table
    alter_specification

alter_specification:
    ALTER COLUMN column column_definition
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE Syntax (SQL Server)](Data-Definition-Statements#sql-server)