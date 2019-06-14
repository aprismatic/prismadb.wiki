## Proxy Images
#### MySQL Repository: `aprismatic.azurecr.io/prismadb-proxy-mysql`
#### SQL Server Repository: `aprismatic.azurecr.io/prismadb-proxy-mssql`
#### PostgreSQL Repository: `aprismatic.azurecr.io/prismadb-proxy-postgres`
#### MySQL Repository (Trial builds): [`aprismatic/prismadb-proxy-mysql-trial`](https://hub.docker.com/r/aprismatic/prismadb-proxy-mysql-trial)
#### SQL Server Repository (Trial builds): [`aprismatic/prismadb-proxy-mssql-trial`](https://hub.docker.com/r/aprismatic/prismadb-proxy-mssql-trial)
#### PostgreSQL Repository (Trial builds): [`aprismatic/prismadb-proxy-postgres-trial`](https://hub.docker.com/r/aprismatic/prismadb-proxy-postgres-trial)

##### NOTE: Trial versions of the Prisma/DB Proxy have settings import/export disabled.

Tag | Description
--- | ---
`latest` |  Same as `alpine`
`alpine` | Latest Linux Alpine build
`win-1809` | Latest Windows Server 1809 build
`debug` | Same as `debug-alpine`
`debug-alpine` | Latest Linux Alpine build with query & response console output
`debug-win-1809` | Latest Windows Server 1809 build with query & response console output
`x.x` | Same as `x.x-alpine`
`x.x-alpine` | Latest `major.minor` version Linux Alpine build
`x.x-win-1809` | Latest `major.minor` version Windows Server 1809 build
`x.x-debug` | Same as `x.x-debug-alpine`
`x.x-debug-alpine` | Latest `major.minor` version Linux Alpine build with query & response console output
`x.x-debug-win-1809` | Latest `major.minor` version Windows Server 1809 build with query & response console output
`x.x.x.x` | Same as `x.x.x.x-alpine`
`x.x.x.x-alpine` | Exact version of Linux Alpine build
`x.x.x.x-win-1809` | Exact version of Windows Server 1809 build
`x.x.x.x-debug` | Same as `x.x.x.x-debug-alpine`
`x.x.x.x-debug-alpine` | Exact version of Linux Alpine build with query & response console output
`x.x.x.x-debug-win-1809` | Exact version of Windows Server 1809 build with query & response console output


## Supporting Images
### MySQL Server Images
#### Repository: [`aprismatic/prismadb-mysql`](https://hub.docker.com/r/aprismatic/prismadb-mysql)

Tag | Description
--- | ---
`latest` | Same as `5.7`
`5.7` | MySQL Community Server 5.7 with UDFs necessary for homomorphic operations

### SQL Server Images
#### Repository: [`aprismatic/mssql-server-linux-fulltext`](https://hub.docker.com/r/aprismatic/mssql-server-linux-fulltext)

Tag | Description
--- | ---
`latest` | SQL Server 2017 with full-text search installed necessary for `WILDCARD` encryption on Ubuntu 16.04

#### Repository: [`aprismatic/mssql-server-windows-developer-fulltext`](https://hub.docker.com/r/aprismatic/mssql-server-windows-developer-fulltext)

Tag | Description
--- | ---
`latest` | SQL Server 2017 Developer Edition with full-text search installed necessary for `WILDCARD` encryption on Windows Server Core 2019

#### Repository: [`mcr.microsoft.com/mssql/server`](https://hub.docker.com/_/microsoft-mssql-server)

Tag | Description
--- | ---
`latest` | Official image for Microsoft SQL Server on Linux for Docker Engine<br>Only use this if `WILDCARD` encryption will not be used in the deployment

#### Repository: [`microsoft/mssql-server-windows-developer`](https://hub.docker.com/r/microsoft/mssql-server-windows-developer/)

Tag | Description
--- | ---
`latest` | Official Microsoft SQL Server Developer Edition images for Windows Containers<br>Only use this if `WILDCARD` encryption will not be used in the deployment

### PostgreSQL Server Images
#### Repository: [`aprismatic/prismadb-postgres`](https://hub.docker.com/r/aprismatic/prismadb-postgres)

Tag | Description
--- | ---
`latest` | Same as `10`
`10` | PostgreSQL Server 10 with Prisma/DB UDFs necessary for homomorphic operations