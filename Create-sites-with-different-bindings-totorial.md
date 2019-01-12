### Objective

Deploy a site which will be available at:

http://localhost/ and https://localhost/     
http://simplesite/ and https://simplesite/     
http://192.168.3.1/ and https://192.168.3.1/     
http://192.168.3.1:1000/ and https://192.168.3.1:1001/     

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
            {"CertificateThumbPrint": "cde470dac59b4fe89ad0f7ef3ecd3ecf9deb898d"},
            {"HostName":"simplesite"},
            {"HostName":"simplesite", "CertificateThumbPrint": "cde470dac59b4fe89ad0f7ef3ecd3ecf9deb898d"},
            {"IpAddress":"192.168.3.1"},
            {"IpAddress":"192.168.3.1", "CertificateThumbPrint": "cde470dac59b4fe89ad0f7ef3ecd3ecf9deb898d"},
            {"IpAddress":"192.168.3.1", "Port":1000 },
            {"IpAddress":"192.168.3.1", "Port":1001, "CertificateThumbPrint": "cde470dac59b4fe89ad0f7ef3ecd3ecf9deb898d"}
         ]
        }
      ]
    }
  ]
}

```
### Result of the deployment
A site with the binding below has been added.

![](https://pp.userapi.com/c851420/v851420132/8d1db/2DSwiXpmEWk.jpg)