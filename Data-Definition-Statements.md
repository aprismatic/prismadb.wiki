## CREATE TABLE Syntax
### MySQL
```
CREATE TABLE table_name
    (create_definition,...)

create_definition:
    column_name column_definition

column_definition:
    data_type [encryption_option] [NOT NULL | NULL] [DEFAULT default_value]

encryption_option:
    ENCRYPTED [FOR (encryption_type,...)]
```
* For more information on `table_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `data_type`, refer to [Data Types (MySQL)](Data-Types#mysql)
* `default_value` can be `CURRENT_TIMESTAMP`, or literal values defined at [Language Structure - Literal Values (MySQL)](Language-Structure#mysql)
* For more information on `encryption_type`, refer to [Encryption Types](Encryption-Types)
* If the optional `[FOR (encryption_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.

### SQL Server
```
CREATE TABLE table_name
    (create_definition,...)

create_definition:
    column_name column_definition

column_definition:
    data_type [encryption_option] [NOT NULL | NULL] [DEFAULT default_value]

encryption_option:
    ENCRYPTED [FOR (encryption_type,...)]
```
* For more information on `table_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `data_type`, refer to [Data Types (SQL Server)](Data-Types#sql-server)
* For more information on `default_value`, refer to [Language Structure - Literal Values (SQL Server)](Language-Structure#sql-server)
* For more information on `encryption_type`, refer to [Encryption Types](Encryption-Types)
* If the optional `[FOR (encryption_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.

## ALTER TABLE Syntax
### MySQL
```
ALTER TABLE table_name
    alter_specification

alter_specification:
    MODIFY COLUMN column_name column_definition
```
* For more information on `table_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE Syntax (MySQL)](Data-Definition-Statements#mysql)

### SQL Server
```
ALTER TABLE table_name
    alter_specification

alter_specification:
    ALTER COLUMN column_name column_definition
```
* For more information on `table_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE Syntax (SQL Server)](Data-Definition-Statements#sql-server)