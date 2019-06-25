## 1. Setting Up
In any deployment, there will be 2 components, the actual database server, and the Prisma/DB proxy.

### 1.1. Database Server
Prisma/DB currently supports PostgreSQL, MySQL, MariaDB, CockroachDB and Microsoft SQL Server. If you already have a running installation of any of those databases, you will not need to do anything else for the database server component.

However, if you would like to use homomorphic encryption schemes such as `ADDITION` and `MULTIPLICATION`, the database server needs to have Prisma/DB's custom user-defined functions (UDF) installed. The easiest way to get a database server running with Prisma/DB's UDFs is to use our [supporting Docker images](Docker-Images#supporting-images). Sample scripts to get the database server up and running are available in our [code section](https://github.com/PrismaDB/PrismaDB/tree/master/sample-scripts), for example, [this is a script for PostgreSQL](https://github.com/PrismaDB/PrismaDB/blob/master/sample-scripts/postgres/bash/basic/run-db.sh).

### 1.2. Prisma/DB Proxy
Depending on your database server, you would need to use the appropriate build of the Prisma/DB proxy. For example, if your database is MySQL, you will use the MySQL build, and if your database is CockroachDB, you will use the PostgreSQL build. For easy deployment, Prisma/DB proxies are packaged as Docker images, with the full list [here](Docker-Images). Trial builds are publicly available, but have settings importing and exporting disabled.

Sample scripts to get the Prisma/DB proxy up and running are available in our [code section](https://github.com/PrismaDB/PrismaDB/tree/master/sample-scripts), for example, [this is a script for PostgreSQL](https://github.com/PrismaDB/PrismaDB/blob/master/sample-scripts/postgres/bash/basic/run-proxy.sh). Full set of configuration options are available [here](Configuration-Options) to customize the behavior of the proxy.


## 2. First Start
You may now login to the Prisma/DB proxy using any credentials that matches those in the actual database server. Do note that certain actions (e.g. `PRISMADB...` commands) can only executed by the administrative user. The administrative user is the database's root user (e.g. `sa` for SQL Server) by default, but can be changed with the [configuration options](Configuration-Options) in step 1.

### 2.1 If you are running the MySQL version of Prisma/DB Proxy
Due to how the MySQL protocol is designed, the Primsa/DB proxy is unable to obtain the user's password from the client during authentication. Therefore, on first start, you will need to tell the proxy what are the credentials that it will be authenticating with. To do this, login to the proxy using the following credentials: username=`init`, password=`init` as how you would a normal user, and perform the [`REGISTER USER`](Native-Commands#register-user-mysql-only) command for your intended user. You can now logout, and log back in as the intended user. For security reasons, once a user has been registered, the `init/init` credentials is immediately disabled by the proxy.

## 3. Creating Tables