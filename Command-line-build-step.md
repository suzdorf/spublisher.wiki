### Overview

Command line build step allows you to execute command lines one by one in the command prompt. If one line executed successfully another one will be executed.

All the console output received from the command line execution will be logged to the console.
 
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

### "Commands"

Command line build step object contains the  _Commands_ property. In that property there is an array of strings. Each string is a seperate command line. Spublisher will execute that commands one by one. If one of the commands returns unsuccessful result the execution of the configuration will end with the error.

```

{
  "BuildSteps": [
    {
      ...
      "Type": "cmd",
      "Commands": [],
       ...
    }
  ]
}

```
By default this parameter is an empty array.

### "RunAsAdministrator"

Command line build step object contains a _RunAsAdministrator_ property. If there are the commands which can be successfully executed only in case the command prompt has been run as administrator you can set this parameter to true. If a user decides to execute the configuration containing this step without administrator permissions he will get an error message asking him to run the command prompt as administrator.

```

{
  "BuildSteps": [
    {
      ...
      "Type": "cmd",
      "RunAsAdministrator": true,
       ...
    }
  ]
}

```

By deafult this parameter is set to **"false"**. When you enable this parameter you should run spublisher as administrator otherwise you will get an error.