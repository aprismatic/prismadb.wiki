## MySQL
#### Repository: `aprismatic.azurecr.io/prismadb-proxy-mysql`

Tag | Description
--- | ---
`latest` |  Same as `alpine`
`alpine` | Latest Linux Alpine build
`win-sac2016` | Latest Windows Server 2016 build
`debug` | Same as `debug-alpine`
`debug-alpine` | Latest Linux Alpine build with query & response console output
`debug-win-sac2016` | Latest Windows Server 2016 build with query & response console output
`x.x` | Same as `x.x-alpine`
`x.x-alpine` | Latest `major.minor` version Linux Alpine build
`x.x-win-sac2016` | Latest `major.minor` version Windows Server 2016 build
`debug-x.x` | Same as `debug-x.x-alpine`
`debug-x.x-alpine` | Latest `major.minor` version Linux Alpine build with query & response console output
`debug-x.x-win-sac2016` | Latest `major.minor` version Windows Server 2016 build with query & response console output
`x.x.x.x` | Same as `x.x.x.x-alpine`
`x.x.x.x-alpine` | Exact version of Linux Alpine build
`x.x.x.x-win-sac2016` | Exact version of Windows Server 2016 build
`debug-x.x.x.x` | Same as `debug-x.x.x.x-alpine`
`debug-x.x.x.x-alpine` | Exact version of Linux Alpine build with query & response console output
`debug-x.x.x.x-win-sac2016` | Exact version of Windows Server 2016 build with query & response console output

## SQL Server
#### Repository: `aprismatic.azurecr.io/prismadb-proxy-mssql`

Tag | Description
--- | ---
`latest` |  Same as `alpine`
`alpine` | Latest Linux Alpine build
`win-sac2016` | Latest Windows Server 2016 build
`debug` | Same as `debug-alpine`
`debug-alpine` | Latest Linux Alpine build with query & response console output
`debug-win-sac2016` | Latest Windows Server 2016 build with query & response console output
`x.x` | Same as `x.x-alpine`
`x.x-alpine` | Latest `major.minor` version Linux Alpine build
`x.x-win-sac2016` | Latest `major.minor` version Windows Server 2016 build
`debug-x.x` | Same as `debug-x.x-alpine`
`debug-x.x-alpine` | Latest `major.minor` version Linux Alpine build with query & response console output
`debug-x.x-win-sac2016` | Latest `major.minor` version Windows Server 2016 build with query & response console output
`x.x.x.x` | Same as `x.x.x.x-alpine`
`x.x.x.x-alpine` | Exact version of Linux Alpine build
`x.x.x.x-win-sac2016` | Exact version of Windows Server 2016 build
`debug-x.x.x.x` | Same as `debug-x.x.x.x-alpine`
`debug-x.x.x.x-alpine` | Exact version of Linux Alpine build with query & response console output
`debug-x.x.x.x-win-sac2016` | Exact version of Windows Server 2016 build with query & response console output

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
`latest` | Linux SQL Server with full-text search installed necessary for `WILDCARD` encryption

#### Repository: [`aprismatic/mssql-server-windows-developer-fulltext`](https://hub.docker.com/r/aprismatic/mssql-server-windows-developer-fulltext)

Tag | Description
--- | ---
`latest` | Windows SQL Server with full-text search installed necessary for `WILDCARD` encryption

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