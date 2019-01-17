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
