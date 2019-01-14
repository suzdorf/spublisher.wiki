### What is spublisher? 

Spublisher is a user-friendly deployment configuration running tool for developers and DevOps engineers who want to automate their development lifecicle.

### What can you do with spublisher? 
Spublisher can run configurations written in the Json format which allow you to perform in some order the following operations:

* Run commands from the command line
* Deploy applications to Internet Information Services (IIS)
* Create databases
* Execute sql scripts
* Restore backup files

### Terminology

* **Configuration** - a combination of settings defining the build process. Configurations are stored in the specific build configuration files. Configuration contains build steps which are executed by spublisher application in the particular order.
* **Build step** - a task to be executed. Each build step is capable of some kind of operations. It contains a description of the particular actions and setups.  
* **Build configuration file** - a file which contains configuration in json format. By default its name is _spublisher.json_. But a user has the ability to have multiple configuration files in the same directory with different names.

### Build configuration file overview

Build configuration file is a json file which contains an object as a root element. That object should contain *"BuildSteps"* property which contains an array of build steps. After a user executes that configuration file the build steps in that property will be executed one by one.

Example:
```
{
  "BuildSteps": [
    {
      "Name": "Build server application", 
      "Type": "cmd" 
	  .. 
    },
	    {
      "Name": "Build Client application",
      "Type": "cmd"
	  ...
    },
    {
      "Name": "Deploy to IIS",
      "Type": "iis"
	  ...
    },
    ...
  ]
}

```

### How to execute a configuration?

1. Create a configuration file.
2. Move it to the location you need and give it a _spublisher.json_ name.
3. Run cmd in the directory where the file is located and execute the following line:

```
  spublisher

```

### How to execute a configuration with a different name?

1. Create a configuration file.
2. Move it to the location you need and give it a name you want (eg. myconfiguration.json)
3. Run cmd in the directory where the file is located and execute the following line:

```
  spublisher myconfiguration

```

### Build Steps description

* [Command line build step](https://github.com/suzdorf/spublisher/wiki/Command-line-build-step)
* [IIS management build step](https://github.com/suzdorf/spublisher/wiki/IIS-management-build-step)
* [Sql build step](https://github.com/suzdorf/spublisher/wiki/Sql-build-step)

### Other Features
- **Logs**

Additional information about the exceptions happenning during the exution of the spublisher is written to the _logs.txt_ file which is situated in _%USERPROFILE%\AppData\Local\spublisher\logs_ folder.
