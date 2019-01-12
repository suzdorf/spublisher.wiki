### Objective

Deploy a site which will be available at:

http://localhost/ and https://localhost/          
http://simplesite/           
http://192.168.3.1/ and http://simplesite/       
http://192.168.3.1:1000/ and http://simplesite:1000/          

### Project structure

```

rootfolder/
|----www/
|    |--index.html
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
          "Bindings": [
            {},
            {"CertificateThumbPrint": "cde470dac59b4fe89ad0f7ef3ecd3ecf9deb898d" },
            {"HostName":"simplesite"},
            {"IpAddress":"192.168.3.1", "HostName":"simplesite" },
            {"IpAddress":"192.168.3.1", "HostName":"simplesite" , "Port":1000 }
         ]
        }
      ]
    }
  ]
}

```
### Result of the deployment
A site with the binding below has been added.

![](https://pp.userapi.com/c851420/v851420132/8d20a/YiMfdUpma20.jpg)