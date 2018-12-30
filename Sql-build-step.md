### Sql build step

Sql build step allows you to create databases and run sql scripts.

In the example below we create the database with the name "test and run "script.sql" and  scripts from folder "scripts" for that database:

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

- **"ConnectionString"** parameter

In this parameter you provide a connection string to the database.

```

{
  "BuildSteps": [
    {
      ...
      "ConnectionString": "Server=(local);Integrated Security=SSPI;",
      ...
    }
  ]
}

```

This parameter is required. 

- **"Databases"** parameter

In this parameter you add an array of objects which contain an instructions for creating database and running the scripts for it.

```

{
  "BuildSteps": [
    {
      ...
      "Databases": [{...}, {...}, ...],
      ...
    }
  ]
}

```
This parameter is not required.

- **"DatabaseName"** parameter

In this parameter you provide a database name which you want to create in case it does not exist. The scripts in that database object will be executed for that database.

```

{
  "BuildSteps": [
    {
      ...
      "Databases": [
        {
          "DatabaseName": "somedatabase",
           ...
          ] 
        },
      ...
    }
  ]
}

```

This parameter is not required. In case it is null or empty the scripts will be executed for the "master" database.

- **"Scripts"** parameter

In this parameter you add an array of objects which contain a list of scripts to be executed.

```

{
  "Scripts": [
    {
      ...
      "Databases": [
        {
          ...
          "Scripts": [
            { ... },
            { ... }
          ] 
        }
      ],
      ...
    }
  ]
}

```
This parameter is not required.

- **"Path"** parameter

In this parameter you provide a relative or an absolute path to the script or to the scripts folder.

```

{
  "BuildSteps": [
    {
      ...
      "Databases": [
        {
          ...
          "Scripts": [
            { "Path": "\\src\\script.sql" }
          ] 
        }
      ]
      ...
    }
  ]
}

```

This parameter is required. 

- **"IsFolder"** parameter

If this parameter is true the "Path" value will be considered as the path to the folder. The scripts from that folder will be run in alphabetical order

```

{
  "BuildSteps": [
    {
      ...
      "Databases": [
        {
          ...
          "Scripts": [
            { "Path": "\\src\\scripts", "IsFolder":  true }
          ] 
        }
      ]
      ...
    }
  ]
}

```

This parameter is not required. By default it is false.
