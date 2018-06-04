# Microsoft SQL Server

## The command to show the databases
 * Install sqlcmd utility
~~~sql
-- Run Procedure to show the databases
sqlcmd -S host -U sa -P password -Q "sp_databases"
-- Run under the same machine
sqlcmd -E -S SERVER\INSTANCE -Q "sp_databases"
-- Run by Select Statement
SELECT NAME FROM sys.sysdatabases
~~~

## The command to show the database data directory: ==
~~~sql
sqlcmd -h-1 -U sa -P Mapadm99 -Q "set nocount on; SELECT SUBSTRING(physical_name, 1, CHARINDEX(N'master.mdf', LOWER(physical_name)) - 1) FROM master.sys.master_files  WHERE database_id = 1 AND file_id = 1"
~~~

### Notice
The query string must be quoted by double quote "
