In this tutorial we will deploy to localhost a simple static application with only one page "index.html" in it.

### Create site content

* Create an empty directory in some location. In this example _**C:\www**_ will be used.
* Create in that directory an Html file _index.html_ with the content:
![](https://pp.userapi.com/c846216/v846216733/16c870/AmBOWs7nZpw.jpg)

### Create Configuration
* Create an empty directory in some location. In this example _**C:\deployment**_ will be used.
* Create in that directory a spublisher configuration file _spublisher.json_ with the content:
```
{
  "BuildSteps": [
    {
      "Name": "Create a simple site with static html page",
      "Type": "iis",
      "Sites": [
        {
          "Name": "simplesite",
          "Path": "..\\www",
          "Bindings": [{}]
        }
      ]
    }
  ]
}
```
### Run configuration
* Run cmd as administrator and execute the following commands:
```
cd C:\deployment
spublisher

```
* Spublisher will succesfully execute configuration and log to console messages:
![](https://pp.userapi.com/c846216/v846216733/16c90d/6IYa-QWs0z0.jpg)

* If you don't have any other sites binded to http:\\localhost:80 you can go to that url in your browser and find out the page we have created:
![](https://pp.userapi.com/c846216/v846216733/16c914/u99DyurYhhk.jpg)
* Also you can go to the IIS Manager and find the application and its bindings
![](https://pp.userapi.com/c846216/v846216733/16c91b/rIG3gdSZEsI.jpg)