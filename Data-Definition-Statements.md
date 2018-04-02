## CREATE TABLE Syntax
```sql
CREATE TABLE tbl_name
    (create_definition,...)

create_definition:
    col_name column_definition

column_definition:
    data_type [enc_option] [NOT NULL | NULL] 

data_type:
    BIT[(length)]
  | INT[(length)]
  | DOUBLE[(length,decimals)]
  | FLOAT[(length,decimals)]
  | DECIMAL[(length[,decimals])]
  | DATE
  | TIMESTAMP
  | DATETIME
  | VARCHAR(length)
  | VARBINARY(length)
  | TEXT
  | ENUM(value1,value2,value3,...)

enc_option:
    ENCRYPTED [FOR (enc_type,...)]

enc_type:
    STORE
  | SEARCH
  | INTEGER_ADDITION
  | INTEGER_MULTIPLICATION
```

