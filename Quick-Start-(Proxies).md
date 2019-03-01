## Program Configuration
The Prisma/DB proxies can be started with the configuration either set in command-line, a JSON file or as environment variables.

If a configuration option is present in multiple locations, they will be loading in the following order, with the next location overwriting the previous configuration set:

1. JSON file
1. Environment variables
1. Command-line

### MySQL
Connect to database at example.com:3306 :
> dotnet PrismaDB-Proxy-MySQL.dll -l 4000 -s example.com -t 3306 -d MyTestDB -u root -p PasswordFor_root


Command line arguments:

     -s , --ServerAddress       Network address of the MySQL.
     JSON/Env: "ServerAddress"    REQUIRED

     -t , --ServerPort          TCP port, on which the MySQL listens.
     JSON/Env: "ServerPort"       NOT REQUIRED  Default: 3306

     -d , --Database            Name of the database to use.
     JSON/Env: "Database"         NOT REQUIRED

     -u , --UserId              Username to authenticate the session with the database server.
     JSON/Env: "UserId"           NOT REQUIRED  Default: root

     -p , --Password            Password that matches the username.
     JSON/Env: "Password"         NOT REQUIRED  Default:

     -l , --ListenPort          Local port, on which the proxy will listen.
     JSON/Env: "ListenPort"       NOT REQUIRED  Default: 3306

     -a , --ListenAddress       Local IP address, on which the proxy will listen.
     JSON/Env: "ListenAddress"    NOT REQUIRED  Default: 0.0.0.0


Plugin arguments:

     -ds , --DatabaseSettings   Path to the JSON file with Prisma/DB database settings.
     JSON/Env: "DatabaseSettings" NOT REQUIRED

     -au , --AdminUserId        Username to authenticate the session with Prisma/DB administrative rights.
     JSON/Env: "AdminUserId"      NOT REQUIRED  Default: root


Other arguments:

     -? , --Help                Displays this help text.
                                  NOT REQUIRED


### SQL Server
  Connect to named instance 127.0.0.1\MSSQLInstance :
> dotnet PrismaDB-Proxy-MSSQL.dll -l 4000 -s 127.0.0.1\MSSQLInstance -d MyTestDB -u sa -p PasswordFor_sa

  Connect to database at example.com:1433 :
> dotnet PrismaDB-Proxy-MSSQL.dll -l 4000 -s example.com,1433 -d MyTestDB -u sa -p PasswordFor_sa


Command line arguments:

     -s , --DataSource          Network address (with port / instance) of the SQL Server.
     JSON/Env: "DataSource"       REQUIRED

     -d , --InitialCatalog      Name of the database to use.
     JSON/Env: "InitialCatalog"   REQUIRED

     -u , --UserId              Username to authenticate the session with the database server.
     JSON/Env: "UserId"           NOT REQUIRED  Default: sa

     -p , --Password            Password that matches the username.
     JSON/Env: "Password"         NOT REQUIRED  Default:

     -l , --ListenPort          Local port, on which the proxy will listen.
     JSON/Env: "ListenPort"       NOT REQUIRED  Default: 1433

     -a , --ListenAddress       Local IP address, on which the proxy will listen.
     JSON/Env: "ListenAddress"    NOT REQUIRED  Default: 0.0.0.0

     -n , --ServerName          Name of proxy server to display to clients.
     JSON/Env: "ServerName"       NOT REQUIRED  Default: Prisma/DB Proxy


Plugin arguments:

     -ds , --DatabaseSettings   Path to the JSON file with Prisma/DB database settings.
     JSON/Env: "DatabaseSettings" NOT REQUIRED

     -au , --AdminUserId        Username to authenticate the session with Prisma/DB administrative rights.
     JSON/Env: "AdminUserId"      NOT REQUIRED  Default: sa


Other arguments:

     -? , --Help                Displays this help text.
                                  NOT REQUIRED