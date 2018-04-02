## CREATE TABLE Syntax
```
CREATE TABLE tbl_name
    (create_definition,...)

create_definition:
    col_name column_definition

column_definition:
    data_type [enc_option] [NOT NULL | NULL] [DEFAULT default_value] [AUTO_INCREMENT]

data_type:
    INT[(length)]
  | CHAR[(length)]
  | VARCHAR(length)
  | TEXT[(length)]
  | BINARY[(length)]
  | VARBINARY(length)
  | DATETIME
  | TIMESTAMP
  | DOUBLE[(length,decimals)]
  | ENUM(value1,value2,value3,...)

enc_option:
    ENCRYPTED [FOR (enc_type,...)]

enc_type:
    STORE
  | SEARCH
  | INTEGER_ADDITION
  | INTEGER_MULTIPLICATION
```

