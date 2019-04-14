### MySQL
```
UPDATE table SET
    assignment,...
    [WHERE where_condition]

assignment:
    column = expression

where_condition:
    expression
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
UPDATE table1
    SET col1 = 12, col2 = 'abc'
    WHERE ( col3 = 0 ) AND ( col4 = 'test' );
```
```
UPDATE `table1`
    SET `col1` = 0;
```
---
### SQL Server
```
UPDATE table SET
    assignment,...
    [WHERE where_condition]

assignment:
    column = expression

where_condition:
    expression
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
UPDATE Table1
    SET Col1 = 12, Col2 = 'abc'
    WHERE ( Col3 = 0 ) AND ( Col4 = 'test' );
```
```
UPDATE [Table1]
    SET [Col1] = 0;
```
---
### PostgreSQL
```
UPDATE table SET
    assignment,...
    [WHERE where_condition]

assignment:
    column = expression

where_condition:
    expression
```
* For more information on `table`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `expression`, refer to [Language Structure - Expression Syntax](Language-Structure#expression-syntax)
#### Examples
```
UPDATE table1
    SET col1 = 12, col2 = 'abc'
    WHERE ( col3 = 0 ) AND ( col4 = 'test' );
```
```
UPDATE "table1"
    SET "col1" = 0;
```