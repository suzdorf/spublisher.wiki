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