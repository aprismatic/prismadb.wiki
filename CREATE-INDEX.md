### MySQL
```
CREATE INDEX index_name ON table (column,...)
```
* `index_name` follows the rules of table names.
* Creating an index on an encrypted column will create indexes on both actual `SEARCH` and `RANGE` columns, if available.
* For more information on `table`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (MySQL)](Language-Structure#mysql-1)
#### Examples
```
CREATE INDEX idx1 ON table1 (col1, col2);
```
```
CREATE INDEX `idx1` ON `table1` (`col1`, `col2`);
```
---
### SQL Server
```
CREATE INDEX index_name ON table (column,...)
```
* `index_name` follows the rules of table names.
* Creating an index on an encrypted column will create indexes on both actual `SEARCH` and `RANGE` columns, if available.
* For more information on `table`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (SQL Server)](Language-Structure#sql-server-1)
#### Examples
```
CREATE INDEX Idx1 ON Table1 (Col1, Col2);
```
```
CREATE INDEX [Idx1] ON [Table1] ([Col1], [Col2]);
```
---
### PostgreSQL
```
CREATE INDEX index_name ON table (column,...)
```
* `index_name` follows the rules of table names.
* Creating an index on an encrypted column will create indexes on both actual `SEARCH` and `RANGE` columns, if available.
* For more information on `table`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
* For more information on `column`, refer to [Language Structure - Schema Object Names (PostgreSQL)](Language-Structure#postgresql-1)
#### Examples
```
CREATE INDEX idx1 ON table1 (col1, col2);
```
```
CREATE INDEX "idx1" ON "table1" ("col1", "col2");
```