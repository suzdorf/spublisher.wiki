### Objective

Deploy a static site with an index.html page to IIS which will be available at http://localhost

### Project structure

```

rootfolder/
|----www/
|    |--index.html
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
          "Bindings": [{}]
        }
      ]
    }
  ]
}
```
### Result of the deployment
![](https://pp.userapi.com/c846216/v846216733/16c91b/rIG3gdSZEsI.jpg)