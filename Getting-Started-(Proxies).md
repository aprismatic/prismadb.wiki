## 1. Setting Up
In any deployment, there will be 2 components, the actual database server, and the Prisma/DB proxy.

### 1.1. Database Server
Prisma/DB currently supports PostgreSQL, MySQL, MariaDB, CockroachDB and Microsoft SQL Server. If you already have a running installation of any of those databases, you will not need to do anything else for the database server component.

However, if you would like to use homomorhpic encryption schemes such as `ADDITION` and `MULTIPLICATION`, the database server would need to have Prisma/DB's custom user-defined functions (UDF) installed. The easiest way to get a database server running with Prisma/DB's UDFs is to use our [supporting Docker images](Docker-Images#supporting-images). Sample scripts to get the database server up and running are available in our [code section](https://github.com/PrismaDB/PrismaDB/tree/master/sample-scripts), for example, [this is a script for PostgreSQL](https://github.com/PrismaDB/PrismaDB/blob/master/sample-scripts/postgres/bash/basic/run-db.sh).

### 1.2. Prisma/DB Proxy
