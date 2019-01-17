### Overview
Sql build step allows you to create databases and run sql scripts. It provides a possibility to interact with MS Sql Server, My Sql and PostgreSQL databases. Sql build step has a _Databases_ property. That property contains an array of _Database_ objects. Each Database object contains an info about:   
- a database which should be created
- about the scripts which should be executed

### How to create a database?
To do this you have to add a connection string of your database server and provide a database name as in the example below.

```
{
  "BuildSteps": [
    {
      "Name": "Executing sql scripts",
      "Type": "sql",
      "ConnectionString": "Server=(local);Integrated Security=SSPI;",
      "Databases": [
        {
          "DatabaseName": "test"
        }
      ]
    }
  ]
}

```
### How to execute a script?

To execute scripts there is a special _Scripts_ property which contains an array of paths to the scripts or to the folders with scripts. The scripts will be executed one by one. The _Path_ property should contain an absolute or the relative path.

 In the example below a script with _script.sql_ name will be executed:

```
{
  "BuildSteps": [
    {
      "Name": "Executing sql scripts",
      "Type": "sql",
      "ConnectionString": "Server=(local);Integrated Security=SSPI;",
      "Databases": [
        {
          "Scripts": [
            { "Path": "\\src\\script.sql" }
          ] 
        }
      ]
    }
  ]
}

```
If you want to specify a database for which you want to execute scripts you should provide a _DatabaseName_ property in the _Database_ object.

If you want to specify a folder with scripts you should add _IsFolder_ parameter with _true_ value. The scripts from that folder will be executed in the alphabetical order.

In the example below we create a database with the name "test" and run "script.sql" and  scripts from folder "scripts" for that database:

```
{
  "BuildSteps": [
    {
      "Name": "Executing sql scripts",
      "Type": "sql",
      "ConnectionString": "Server=(local);Integrated Security=SSPI;",
      "Databases": [
        {
          "DatabaseName": "test",
          "Scripts": [
            { "Path": "\\src\\script.sql" },
            { "Path": "\\src\\scripts", "IsFolder":  true }
          ] 
        }
      ]
    }
  ]
}

```

### How to specify a database server type? 
By default server type is set to MS SQL Server. If you want to use another you should provide in the buidl step object a _ServerType_ property which can have the following values:

- **mssql** - MS SQL Server
- **mysql** - My SQL
- **postgre** - PostgreSQL

### How to restore a database from the backup file?
Currently the restoring database feature is available only for MSSQL Server and does not provide any restore options. If you need some restoring options the suggestion is to create a custom SQL script for restoring. As for other database types the suggestion is to restore database through the command prompt. 

To restore database for MS SQL Server you have to add a _BackupPath_ property with the realtive or an absolute path to the backup file. Database restoration example below:

```
{
  "BuildSteps": [
    {
      "Name": "Executing sql scripts",
      "Type": "sql",
      "ConnectionString": "Server=(local);Integrated Security=SSPI;",
      "Databases": [
        {
          "DatabaseName": "test",
          "BackupPath": "..\\test.bak"
        }
      ]
    }
  ]
}

```

### Scripts hashing feature

This feature is designed for the type of configurations where you want to update already exisitng database. It allows a user to run only those scripts which have not been executed  for a specific database yet. That is achieved by saving script file sha256 hash number to the certain table in the database.

The algorithm of this feature is the following.

1. Some configuration contains an array of scripts which should be executed for some database.
2. For the first time when you execute that configuration the table with the name **spublisherhashinfo** will be created in the database.
3. Then each script file will be executed and the hash of it will be saved in the **spublisherhashinfo** table.
4. For the next time you run that configuration none of the scripts which hash is already in the **spublisherhashinfo** table will be executed.
5. The scripts which hash is not presented in the database will be executed and their hash will be saved.

### How to disable hashing feature?

To disable a hashing feature you should add _HashingEnabled_ property set to false to _Configuration_, _Build Step_ or _Database_ object. By default this property is set to true


