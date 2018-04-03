## CREATE TABLE Syntax
### MySQL
```
CREATE TABLE tbl_name
    (create_definition,...)

create_definition:
    col_name column_definition

column_definition:
    data_type [enc_option] [NOT NULL | NULL] [DEFAULT default_value]

data_type:
    INT[(length)]
  | CHAR[(length)]
  | VARCHAR(length)
  | TEXT[(length)]
  | BINARY[(length)]
  | VARBINARY(length)
  | DATETIME
  | TIMESTAMP
  | DOUBLE
  | ENUM(value1,value2,value3,...)

enc_option:
    ENCRYPTED [FOR (enc_type,...)]

enc_type:
    STORE
  | SEARCH
  | INTEGER_ADDITION
  | INTEGER_MULTIPLICATION
```

### SQL Server
```
CREATE TABLE tbl_name
    (create_definition,...)

create_definition:
    col_name column_definition

column_definition:
    data_type [enc_option] [NOT NULL | NULL] [DEFAULT default_value]

data_type:
    INT
  | CHAR[(length)]
  | VARCHAR[(length)]
  | NCHAR[(length)]
  | NVARCHAR[(length)]
  | TEXT[(length)]
  | BINARY[(length)]
  | VARBINARY[(length)]
  | UNIQUEIDENTIFIER
  | DATETIME
  | FLOAT[(length)]

enc_option:
    ENCRYPTED [FOR (enc_type,...)]

enc_type:
    STORE
  | SEARCH
  | INTEGER_ADDITION
  | INTEGER_MULTIPLICATION
```

## ALTER TABLE Syntax
```
ALTER TABLE tbl_name
    alter_specification

alter_specification:
    MODIFY COLUMN col_name column_definition
```