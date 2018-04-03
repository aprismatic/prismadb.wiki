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
* For more information on `data_type`, refer to [Data Types (MySQL)](Data-Types#mysql)
* For more information on `enc_type`, refer to [Encryption Types](Encryption-Types)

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
* For more information on `data_type`, refer to [Data Types (SQL Server)](Data-Types#sql-server)
* For more information on `enc_type`, refer to [Encryption Types](Encryption-Types)

## ALTER TABLE Syntax
```
ALTER TABLE tbl_name
    alter_specification

alter_specification:
    MODIFY COLUMN col_name column_definition
```