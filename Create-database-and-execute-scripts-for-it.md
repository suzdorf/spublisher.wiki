### Objective

Create a database with the name "simpledatabase" in MS SQL server using local connection string and Windows authentication type. Execute some scripts for that database.

### Project structure

```
rootfolder/
|----database/
|    |----procedures/
|    |    |--getUsers.sql
|    |    |--addUser.sql
|    |
|    |--createUsersTable.sql
|    |--addDefaultUser.sql
|
|----deployment/
     |--spublisher.json
```

### Configuration file

```
{
  "BuildSteps": [
    {
      "Name": "Create Sql Server database",
      "Type": "sql",
      "ConnectionString": "Server=(local);Integrated Security=SSPI;",
      "Databases": [
        {
          "DatabaseName": "simpledatabase",
          "Scripts": [
            { "Path": "..\\database\\createUsersTable.sql" },
            { "Path": "..\\database\\addDefaultUser.sql" },
            { "Path": "..\\database\\procedures", "IsFolder":  true }
          ]
        }
      ]
    }
  ]
}

```
### Result of the deployment
Database with the name "simpledatabase" has been created. Scripts are executed for that database in the following order:

createUsersTable.sql   
addDefaultUser.sql   
addUser.sql   
getUsers.sql