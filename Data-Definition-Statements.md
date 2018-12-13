## CREATE TABLE Syntax
### MySQL
```
CREATE TABLE table_name
    (create_definition,...)

create_definition:
    column_name column_definition

column_definition:
    data_type [encryption_option] [NOT NULL | NULL] [default_increment_option]

encryption_option:
    ENCRYPTED [FOR (encryption_type,...)]

default_increment_option:
    DEFAULT default_value | AUTO_INCREMENT PRIMARY KEY
```
* For more information on `table_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column_name`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `data_type`, refer to [Data Types (MySQL)](Data-Types#mysql)
* `default_value` can be `CURRENT_TIMESTAMP`, or literal values defined at [Language Structure - Literal Values (MySQL)](Language-Structure#mysql)
* For more information on `encryption_type`, refer to [Encryption Schemes](Encryption-Schemes)
* If the optional `[FOR (encryption_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.
* Currently, `AUTO_INCREMENT` must be paired with  the `PRIMARY KEY` attribute, due to MySQL's restrictions on auto incrementing columns. Future releases will support key attributes to be defined separately.
* Encryption of auto incrementing columns are not supported.
* If an auto incrementing column is not defined, Prisma/DB will create an additional `rowId` column which is not visible to the user for indexing purposes.

### SQL Server
```
CREATE TABLE table_name
    (create_definition,...)

create_definition:
    column_name column_definition

column_definition:
    data_type [encryption_option] [NOT NULL | NULL] [default_increment_option]

encryption_option:
    ENCRYPTED [FOR (encryption_type,...)]

default_increment_option:
    DEFAULT default_value | IDENTITY(1,1)
```
* For more information on `table_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column_name`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `data_type`, refer to [Data Types (SQL Server)](Data-Types#sql-server)
* For more information on `default_value`, refer to [Language Structure - Literal Values (SQL Server)](Language-Structure#sql-server)
* For more information on `encryption_type`, refer to [Encryption Schemes](Encryption-Schemes)
* If the optional `[FOR (encryption_type,...)]` in `enc_option` is omitted, the column will be encrypted with `STORE` by default.
* Currently, only `IDENTITY(1,1)` (seed of 1, increment by 1) incrementing property is supported. Future releases will support customizable seed and increment values.
* Encryption of auto incrementing columns are not supported.
* If an auto incrementing column is not defined, Prisma/DB will create an additional `rowId` column which is not visible to the user for indexing purposes.

## ALTER TABLE Syntax
ALTER TABLE queries are only supported for non-encrypted columns for security and access control reasons. To modify an encrypted column, use the [ENCRYPT](Native-Commands#encrypt) or [DECRYPT](Native-Commands#decrypt) native commands.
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