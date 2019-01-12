### Objective

Restore a database with the name "simpledatabase" from the backup file in MS SQL server using local connection string and Windows authentication type.

### Project structure

```
rootfolder/
|----database/
|    |--simpledatabase.bak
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
          "BackupPath": "..\\database\\simpledatabase.bak"
        }
      ]
    }
  ]
}

```
### Result of the deployment
Database with the name "simpledatabase" has been successfully restored from the file "simpledatabase.bak"