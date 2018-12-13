### MySQL
```
DELETE FROM table
    [WHERE where_condition]

where_condition:
    expression
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
DELETE FROM table1
    WHERE ( col3 = 0 ) AND ( col4 = 'test' );
```
```
DELETE FROM `table1`;
```
---
### SQL Server
```
DELETE FROM table
    [WHERE where_condition]

where_condition:
    expression
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
DELETE FROM Table1
    WHERE ( Col3 = 0 ) AND ( Col4 = 'test' );
```
```
DELETE FROM [Table1];
```