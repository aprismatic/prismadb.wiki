## CREATE TABLE Syntax
### MySQL
```
CREATE TABLE tbl_name
    (create_definition,...)

create_definition:
    col_name column_definition

column_definition:
    data_type [enc_option] [NOT NULL | NULL] [DEFAULT default_value]

enc_option:
    ENCRYPTED [FOR (enc_type,...)]
```
* For more information on `tbl_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `col_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `data_type`, refer to [Data Types (MySQL)](Data-Types#mysql)
* `default_value` can be `CURRENT_TIMESTAMP`, or literal values defined at [Language Structure - Literal Values (MySQL)](Language-Structure#mysql)
* For more information on `enc_type`, refer to [Encryption Types](Encryption-Types)
* If the optional `[FOR (enc_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.

### SQL Server
```
CREATE TABLE tbl_name
    (create_definition,...)

create_definition:
    col_name column_definition

column_definition:
    data_type [enc_option] [NOT NULL | NULL] [DEFAULT default_value]

enc_option:
    ENCRYPTED [FOR (enc_type,...)]
```
* For more information on `tbl_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `col_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `data_type`, refer to [Data Types (SQL Server)](Data-Types#sql-server)
* For more information on `default_value`, refer to [Language Structure - Literal Values (SQL Server)](Language-Structure#sql-server)
* For more information on `enc_type`, refer to [Encryption Types](Encryption-Types)
* If the optional `[FOR (enc_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.

## ALTER TABLE Syntax
### MySQL
```
ALTER TABLE tbl_name
    alter_specification

alter_specification:
    MODIFY COLUMN col_name column_definition
```
* For more information on `col_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE Syntax (MySQL)](Data-Definition-Statements#mysql)

### SQL Server
```
ALTER TABLE tbl_name
    alter_specification

alter_specification:
    ALTER COLUMN col_name column_definition
```
* For more information on `col_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column_definition`, refer to [Data Definition Statements - CREATE TABLE Syntax (SQL Server)](Data-Definition-Statements#sql-server)