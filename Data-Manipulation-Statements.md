## SELECT Syntax
### MySQL
```
SELECT
    select_expression [, select_expression ...]
    [from_clause]
    [join_clause]
    [WHERE where_condition]
    [GROUP BY column_name[, column_name ...]]
    [LIMIT count]
    [order_clause]

select_expression:
    expression [[AS] alias]

from_clause:
    FROM table_ref [, table_ref ...]

join_clause:
    [INNER [LEFT | RIGHT] | OUTER [LEFT | RIGHT] | CROSS] JOIN table_ref

order_clause:
    ORDER BY column_name [ASC | DESC] [, column_name [ASC | DESC] ...]

table_ref:
    table_name [[AS] alias]
```
### SQL Server
```
SELECT
    [TOP count | TOP (count)]
    select_expression [, select_expression ...]
    [from_clause]
    [join_clause]
    [WHERE where_condition]
    [order_clause]

select_expression:
    expression [[AS] alias]

from_clause:
    FROM table_ref [, table_ref ...]

join_clause:
    [INNER [LEFT | RIGHT] | OUTER [LEFT | RIGHT] | CROSS] JOIN table_ref

order_clause:
    ORDER BY column_name [ASC | DESC] [, column_name [ASC | DESC] ...]

table_ref:
    tbl_name [[AS] alias]
```
