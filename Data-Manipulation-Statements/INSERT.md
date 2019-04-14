### MySQL
```
INSERT [INTO] table
    (column,...)
    VALUES
    value-list,...

value-list:
    (expression,...)
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
INSERT INTO table1 (col1, col2, col3, col4)
    VALUES ( 1,  2.7, 'Hello',  '2017-01-01 01:02:03'),
           (12,  0.0, 'Test',   '2015-02-10 01:02:03'),
           ( 0, -123, 'qwerty', '2017-01-01 01:02:03');
```
---
### SQL Server
```
INSERT [INTO] table
    (column,...)
    VALUES
    value-list,...

value-list:
    (expression,...)
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
INSERT INTO Table1 (Col1, Col2, Col3, Col4)
    VALUES ( 1,  2.7, 'Hello',  '2017-01-01 01:02:03'),
           (12,  0.0, 'Test',   '2015-02-10 01:02:03'),
           ( 0, -123, 'qwerty', '2017-01-01 01:02:03');
```
---
### PostgreSQL
```
INSERT [INTO] table
    (column,...)
    VALUES
    value-list,...

value-list:
    (expression,...)
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
INSERT INTO table1 (col1, col2, col3, col4)
    VALUES ( 1,  2.7, 'Hello',  '2017-01-01 01:02:03'),
           (12,  0.0, 'Test',   '2015-02-10 01:02:03'),
           ( 0, -123, 'qwerty', '2017-01-01 01:02:03');
```