## SELECT Syntax
### MySQL
```
SELECT
    * | select_expression,...
    FROM table_ref,...
    [join_clause...]
    [WHERE where_condition]
    [GROUP BY column_name,...]
    [LIMIT count]
    [ORDER BY order_column,...]

select_expression:
    expression [[AS] alias]
  | table_name.*

join_clause:
    [INNER | LEFT [OUTER] | RIGHT [OUTER] | FULL [OUTER] | CROSS] JOIN table_ref [ON column_name = column_name]

where_condition:
    expression

order_column:
    column_name [ASC | DESC]

table_ref:
    table_name [[AS] alias]
```
### SQL Server
```
SELECT
    [TOP count | TOP (count)]
    * | select_expression,...
    FROM table_ref,...
    [join_clause...]
    [WHERE where_condition]
    [GROUP BY column_name,...]
    [ORDER BY order_column,...]

select_expression:
    expression [[AS] alias]
  | table_name.*

join_clause:
    [INNER | LEFT [OUTER] | RIGHT [OUTER] | FULL [OUTER] | CROSS] JOIN table_ref [ON column_name = column_name]

where_condition:
    expression

order_column:
    column_name [ASC | DESC]

table_ref:
    table_name [[AS] alias]
```
