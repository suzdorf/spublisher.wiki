### Command line build step
 
Command line build step allows you to execute command lines one by one in the command prompt. If one line is succeeds another will be executed.
 
In the example below we build a dotnet core application in the specific folder:
```
{
  "BuildSteps": [
    {
      "Name": "Build dotnet core application",
      "Type": "cmd",
      "Commands": [
        "cd C:\\Temp",
        "dotnet build"
      ]
    }
  ]
}

```
- **"RunAsAdministrator"** parameter

If you want to run your command lines with administrator permissions you should add to your build step the following line:

```
"RunAsAdministrator": true

```

By deafult this parameter is set to **"false"**. When you enable this parameter you should run spublisher as administrator otherwise you will get an error.