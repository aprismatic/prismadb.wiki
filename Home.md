Welcome to the PrismaDB wiki! This wiki aims to help you understand and use the Prisma/DB proxy.

Supported SQL queries and commands are described in this wiki, together with its explanation and examples. Any other valid SQL queries will be executed at the actual database directly without passing through the transformative core encryption module.

The current version of this wiki is compatible with **version 0.3.x.x** of Prisma/DB proxies and libraries.

## Contents
1. [Home](https://github.com/PrismaDB/PrismaDB/wiki)
1. [Changelog](Changelog)
1. Getting Started (Proxies)
    1. [Quick Start](Quick-Start)
    1. [Configuration Options](Configuration-Options)
    1. [Sample Docker Scripts](Sample-Docker-Scripts)
    1. [Supported Clients](Supported-Clients)
    1. [Docker Images](Docker-Images)
1. [Getting Started (Libraries)](Getting-Started-(Libraries))
1. [Metasyntax Used](Metasyntax-Used)
1. [Language Structure](Language-Structure)
    1. [Literal Values](Language-Structure#literal-values)
    1. [Schema Object Names](Language-Structure#schema-object-names)
    1. [Expression Syntax](Language-Structure#expression-syntax)
1. [Data Types](Data-Types)
1. [Encryption Schemes](Encryption-Schemes)
    1. [Support Matrix](Encryption-Schemes#support-matrix)
1. Data Definition Statements
    1. [CREATE TABLE](CREATE-TABLE)
    1. [CREATE INDEX](CREATE-INDEX)
    1. [ALTER TABLE](ALTER-TABLE)
    1. [DROP TABLE](DROP-TABLE)
    1. [SHOW TABLES](SHOW-TABLES)
    1. [SHOW COLUMNS](SHOW-COLUMNS)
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
    1. [SAVE OPETREE](Native-Commands#save-opetree)
    1. [REBALANCE OPETREE](Native-Commands#rebalance-opetree)
    1. [REGISTER USER](Native-Commands#register-user-mysql-only)