### Objective

Create a database with the name "simpledatabase" in MS SQL server using local connection string and Windows authentication type.

### Project structure

```

rootfolder/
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
          "DatabaseName": "simpledatabase"
        }
      ]
    }
  ]
}

```
### Result of the deployment
Database with the name "simpledatabase" has been created.