In the previous tutorial we have deployed to localhost a simple static application with only one page "index.html" in it. In this tutorial we will add a virtual directory and an application inside the _simplesite_.

### Create content for application

* Create an empty directory in some location. In this example _**C:\pictures**_ will be used.
* Add an any png file to it with the name **_content.png_**

### Create content for virtual directory

* Create an empty directory in some location. In this example _**C:\scripts**_ will be used.
* Add a javascript file to it with the name **_main.js_** and a content:

```
setTimeout(function() {
  alert("main.js loaded");
},500);

```
### Update index.html

* Go to _**C:\www**_ folder and update **_index.html_** with the content:
```
<head>
<script type="text/javascript" src="scripts/main.js"></script>
</head>
<h2>This is an application deployed through Spublisher </h2>
<img src="pictures/content.png">

```
### Update Configuration file

* Go to  _**C:\deployment**_ and update _spublisher.json_ with the content:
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
          "Bindings": [{}],
          "Applications":[
             {
               "Name": "pictures",
               "Path": "..\\pictures"
             },
             {
               "Name": "scripts",
               "Path": "..\\scripts",
	       "IsVirtualDirectory": true
             }
          ]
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

![](https://pp.userapi.com/c851528/v851528503/8a4a4/26zGqCr-deo.jpg)

* You can go now to the url http:\\localhost and check that image is loaded and the alert message has appeared:

![](https://pp.userapi.com/c851528/v851528503/8a48b/DDDf3WUI26E.jpg)

* In the IIS Manager the application and the virtual directory have appeared:

![](https://pp.userapi.com/c851528/v851528503/8a492/nqzJqLqpAN4.jpg)