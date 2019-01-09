In the previous tutorial we have deployed to localhost a simple static application with only one page "index.html" in it. In this tutorial we will add a virtual directory and an application inside the _simplesite_.

### Create content for application

* Create an empty directory in some location. In this example _**C:\pictures**_ will be used.
* Add an any png file to it with the name **_content.png_**

### Create content for virtual directory

* Create an empty directory in some location. In this example _**C:\scripts**_ will be used.
* Add a javascript file to it with the name **_main.js_** and a content:

```
alert("main.js loaded")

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
               "Path": "..\\scripts"
             }
          ]
        }
      ]
    }
  ]
}
```
