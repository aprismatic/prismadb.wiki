Welcome to the PrismaDB wiki! This wiki aims to help you understand and use the Prisma/DB proxy.

Supported SQL queries and commands are described in this wiki, together with its explanation and examples. Any other valid SQL queries will be executed at the actual database directly without passing through the transformative core encryption module.

The current version of this wiki is compatible with version 0.2.8.171 of the core module.

## Contents
1. [Home](https://github.com/PrismaDB/PrismaDB/wiki)
1. [Getting Started (Proxies)](Getting-Started-(Proxies))
    1. [Quick Start](Getting-Started-(Proxies)#quick-start)
    1. [Configuration Options](Getting-Started-(Proxies)#configuration-options)
    1. [Sample Docker Scripts](Getting-Started-(Proxies)#sample-docker-scripts)
    1. [Supported Clients](Getting-Started-(Proxies)#supported-clients)
    1. [Docker Images](Getting-Started-(Proxies)#docker-images)
1. [Getting Started (Libraries)](Getting-Started-(Libraries))
1. [Metasyntax Used](Metasyntax-Used)
1. [Language Structure](Language-Structure)
    1. [Literal Values](Language-Structure#literal-values)
    1. [Schema Object Names](Language-Structure#schema-object-names)
    1. [Expression Syntax](Language-Structure#expression-syntax)
1. [Data Types](Data-Types)
1. [Encryption Schemes](Encryption-Schemes)
1. Data Definition Statements
    1. [CREATE TABLE](CREATE-TABLE)
    1. [ALTER TABLE](ALTER-TABLE)
    1. [DROP TABLE](DROP-TABLE)
    1. [SHOW TABLES](SHOW#SHOW-TABLES)
    1. [SHOW COLUMNS](SHOW#SHOW-COLUMNS)
1. Data Manipulation Statements
    1. [SELECT](SELECT)
    1. [INSERT](INSERT)
    1. [UPDATE](UPDATE)
    1. [DELETE](DELETE)
1. [Native Commands](Native-Commands)
    1. [EXPORT SETTINGS](Native-Commands#export-settings)
    1. [UPDATE KEYS](Native-Commands#update-keys)
    1. [ENCRYPT](Native-Commands#encrypt)
    1. [DECRYPT](Native-Commands#decrypt)
    1. [REGISTER USER](Native-Commands#register-user-mysql-only)