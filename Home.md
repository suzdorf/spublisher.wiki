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


### Build Steps:

* [Command line build step](https://github.com/suzdorf/spublisher/wiki/Command-line-build-step)
* [IIS management build step](https://github.com/suzdorf/spublisher/wiki/IIS-management-build-step)
* [Sql build step](https://github.com/suzdorf/spublisher/wiki/Sql-build-step)

### Other Features
- **Logs**

Additional information about the exceptions happenning during the exution of the spublisher is written to the _logs.txt_ file which is situated in _%USERPROFILE%\AppData\Local\spublisher\logs_ folder.

- **Configuration name**

By default if you run the _spublisher_ it will run a "spulisher.json" configuration file. If you want to run another configuration file e.g. "yourconfiguration.json" you should call spublisher with parameter: 

```
spublisher yourconfiguration

```