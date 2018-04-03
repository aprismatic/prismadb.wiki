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

enc_type:
    STORE
  | SEARCH
  | INTEGER_ADDITION
  | INTEGER_MULTIPLICATION
```
* For more information on `data_type`, refer to [Data Types (MySQL)](https://github.com/PrismaDB/PrismaDB/wiki/2.-Data-Types#mysql)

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

enc_type:
    STORE
  | SEARCH
  | INTEGER_ADDITION
  | INTEGER_MULTIPLICATION
```
* For more information on `data_type`, refer to [Data Types (SQL Server)](https://github.com/PrismaDB/PrismaDB/wiki/2.-Data-Types#sql-server)

## ALTER TABLE Syntax
```
ALTER TABLE tbl_name
    alter_specification

alter_specification:
    MODIFY COLUMN col_name column_definition
```