### Objective

Deploy a site to IIS which is contained of three parts:

* Angular client
* ASP.NET Core application
* PostgreSQL database

### Project structure

```
rootfolder/
|----client/
|    |----dist/
|    |----node_modules/
|    |----src/
|    |
|    |--angular.json
|    |--package.json
|
|----api/
|    |----bin/
|    |----Controllers/
|    |
|    |--Program.cs
|    |--Startup.cs
|    |--Api.csproj
|
|----database/
|    |----procedures/
|    |    |--getUsers.sql
|    |    |--addUser.sql
|    |
|    |--createUsersTable.sql
|    |--addDefaultUser.sql
|
|----deployment/
|    |--spublisher.json
|
|--simplesite.sln

```

### Configuration file

```
{
  "BuildSteps": [
    {
      "Name": "Build .NET Core Application",
      "Type": "cmd",
      "Commands": [
        "cd ..\\api",
	"dotnet publish -c Debug -o \\bin\\Debug\\netcoreapp2.1"
      ]
    },
    {
      "Name": "Build angular client",
      "Type": "cmd",
      "Commands": [
        "cd ..\\client",
	"call npm install",
	"ng build --prod --extract-css=false"
      ]
    },
    {
      "Name": "Create PostgreSQL database",
      "Type": "sql",
      "ServerType": "postgre",
      "ConnectionString": "Server=localhost;Port=5432;User Id=postgres;Password=12345;Database=postgres;",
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
    },
    {
      "Name": "Create Site in IIS",
      "Type": "iis",
      "Sites": [
        {
          "Name": "simplesite",
          "Path": "..\\client\\dist",
          "Bindings": [{}],
          "Applications": [
             {  
               "Name": "api",
               "Path": "..\\api\\bin\\Debug\\netcoreapp2.1"
             }
          ]
        }
      ]
    }
  ]
}

```
### Result of the deployment
Api project nuget packages have been restored, the project has been built and publshed to _api\bin\Debug\netcoreapp2.1_ folder. Angular client npm packages have been loaded, the project has been published to _client\dist_ folder.
Postgre database with the name "simpledatabase" has been created. Scripts are executed for that database in the following order:

createUsersTable.sql   
addDefaultUser.sql   
addUser.sql   
getUsers.sql

IIS site has been created and is available at http://localhost/

![](https://pp.userapi.com/c851420/v851420447/90962/Fr4B2jMuyX0.jpg)