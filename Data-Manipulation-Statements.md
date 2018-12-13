## SELECT
### MySQL
```
SELECT
    * | select_expression,...
    FROM table_reference,...
    [join_clause...]
    [WHERE where_condition]
    [GROUP BY column,...]
    [LIMIT count]
    [ORDER BY order_column,...]

select_expression:
    expression [[AS] alias]
  | table.*

join_clause:
    [INNER | LEFT [OUTER] | RIGHT [OUTER] | FULL [OUTER] | CROSS] JOIN table_reference [ON column = column]

where_condition:
    expression

order_column:
    column [ASC | DESC]

table_reference:
    table [[AS] alias]
```
### SQL Server
```
SELECT
    [TOP count | TOP (count)]
    * | select_expression,...
    FROM table_reference,...
    [join_clause...]
    [WHERE where_condition]
    [GROUP BY column,...]
    [ORDER BY order_column,...]

select_expression:
    expression [[AS] alias]
  | table.*

join_clause:
    [INNER | LEFT [OUTER] | RIGHT [OUTER] | FULL [OUTER] | CROSS] JOIN table_reference [ON column = column]

where_condition:
    expression

order_column:
    column [ASC | DESC]

table_reference:
    table [[AS] alias]
```
