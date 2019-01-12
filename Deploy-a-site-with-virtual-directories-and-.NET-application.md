### Objective

Deploy a site with a index.html page which will be available at http://localhost/. The site should contain two virtual directories for scripts and content and a .NET application for an API. AppPool with the name "ApiAppPool" will be created for a .NET application.

### Project structure

```

rootfolder/
|----www/
|    |--index.html
|
|----scripts/
|    |--main.js
|    |--jquery-1.10.1.min.js
|
|----styles/
|    |--theme.css
|    |--styles.css
|
|----api/
|    |----bin/
|    |    |--Api.dll
|    |
|    |--Web.config
|
|----deployment/
     |--spublisher.json

```

### Configuration file

```
{
  "BuildSteps": [
    {
      "Name": "Create Site in IIS",
      "Type": "iis",
      "Sites": [
        {
          "Name": "simplesite",
          "Path": "..\\www",
          "Bindings": [{}],
          "Applications": [
             {  
               "Name": "scripts",
               "Path": "..\\scripts",
               "IsVirtualDirectory": true
             },
             {  
               "Name": "styles",
               "Path": "..\\styles",
               "IsVirtualDirectory": true
             },
             {  
               "AppPoolName": "ApiAppPool",
               "Name": "api",
               "Path": "..\\api",
               "ManagedRuntimeVersion": "v4.0"
             }
          ]
        }
      ]
    }
  ]
}
```
### Result of the deployment
A site with two virtual dirctories and a .Net application have been created. Also AppPool with name "ApiAppPool" and CLR version "v4.0" added .

![](https://pp.userapi.com/c851420/v851420595/8d00f/ySoGuQBa9eY.jpg)