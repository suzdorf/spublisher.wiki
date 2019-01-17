### Overview

IIS management build step allows you to create an application tree in IIS. This buildstep requires to run spublisher as administrator. It is capable of:

* Creating application pools
* Creating sites, applications and virtual directories
* Adding to the site _http_ and _https_ bindings

In the example below we will add a simple site :

```

{
  "BuildSteps": [
    {
      "Name": "Create a simple site",
      "Type": "iis",
      "Sites": [
        {
          "Name": "site",
          "Path": "C:\\Dev\\sitesrc"
        }
      ]
    }
  ]
}

```

### How to create an application pool?

IIS build step does not allow to create an application pool without any purposes. The only way to create an application pool is too add _AppPoolName_ property to the _site_ or the _application_. In case application pool with that name does not exist it will be created during execution of the configuration. The modified example with creating of an application pool is below.

```
{
  "BuildSteps": [
    {
      "Name": "Create a simple site",
      "Type": "iis",
      "Sites": [
        {
          "Name": "site",
          "Path": "C:\\Dev\\sitesrc",
          "AppPoolName":"SiteAppPool"
        }
      ]
    }
  ]
}

```

### How to add an application to the site?

That is actually really easy to do. Site object contains an _Applications_ property with an array of object. Each object contains an information about separate application. Our example has been updated with one nested application.

```
{
  "BuildSteps": [
    {
      "Name": "Create a simple site",
      "Type": "iis",
      "Sites": [
        {
          "Name": "site",
          "Path": "C:\\Dev\\sitesrc",
          "AppPoolName":"SiteAppPool",
          "Applications": [
             {
                "Name": "api",
                "Path": "C:\\Dev\\api"
             }
          ]
        }
      ]
    }
  ]
}

```
### How to add virtual directory?

You can convert an application to avirtual directory. To do this you have to add _IsVirtualDirectory_ property to application and set it to true. By default it is set to false.

### How to add application inside another application or virtual directory? 

And that is the problem which spublisher successfully solves. Application object has _Applications_ property. So, any application or virtual directory is able to contain any amount of other applications or virtual directories. Spublisher will create them recursively. In the configuration below we have added an application to the api application which is accesible at http://localhost/api/v2/.

```
{
  "BuildSteps": [
    {
      "Name": "Create a simple site",
      "Type": "iis",
      "Sites": [
        {
          "Name": "site",
          "Path": "C:\\Dev\\sitesrc",
          "AppPoolName":"SiteAppPool",
          "Applications": [
             {
                "Name": "api",
                "Path": "C:\\Dev\\api",
                "Applications": [
                   {
                      "Name": "v2",
                      "Path": "C:\\Dev\\apiv2"
                   }
                ]
             }
          ]
        }
      ]
    }
  ]
}

```

### How to host a site via https?
Spublisher application allows to add different bindings to the site object. Site object has a property _Bindings_ with an array of binding information. You may configure _IpAddress_, _HostName_, _Port_ and also add https binding by specifying a certificate thumbprint. The example "site" is updated to be accessed via http://site/ and https://site/.

```
{
  "BuildSteps": [
    {
      "Name": "Create a simple site",
      "Type": "iis"
      "Sites": [
        {
          "Name": "site",
          "Path": "C:\\Dev\\sitesrc",
          "AppPoolName":"SiteAppPool",
          "Bindings": [
            { "HostName":"site" },
            { "HostName":"site", "CertificateThumbprint":"cde470dac59b4fe89ad0f7ef3ecd3ecf9deb898d" }
          ],
          "Applications": [
             {
                "Name": "api",
                "Path": "C:\\Dev\\api",
                "Applications": [
                   {
                      "Name": "v2",
                      "Path": "C:\\Dev\\apiv2"
                   }
                ]
             }
          ]
        }
      ]
    }
  ]
}

```

Binding object parameters:

**_"HostName"_**- is a string. Default value is empty.   
**_"IpAddress"_** -is a string. Default value is "*".   
**_"Port"_** - is a number. Default value is 80 for http and 443 for https   
**_"CertificateThumbprint"_** - default value is null.    

If you do not specify a _Bindings_ property default binding for the site will be:  
 
**_"HostName"_** - your site name   
**_"IpAddress"_** - "*"   
**_"Port"_** - 80   

For the first example on the page the site will be accesible at http://site/

### "Name"
Both _Site_ and _Application_ obects contain this property. This property is required and is responsible for the actual name of the application, the site or the virtual directory. You can check that name in IIS Manager. Also this property is responsible for the url path of each application. So, in the examples above the url path for application with "api" name will be http://site/api.

As for the site object this property reflects the url of the site only by default if _Bindings_ property is missing. Otherwise the url will be as it mentioned in bindings.

### "Path"
_Path_ property defines a physical path to the folder with a content which you use for a _Site_ or an _Application_.
It may contain relative or an absolute path.

### "ManagedRuntimeVersion"

You should specify this parameter in your _Site or an _Application_ object in case you want to deploy a .NET Framework asp.net application. Add "v4.0" or "v2.0" values to that parameter depending on .NET Framework version you want to use. 
This parameter is not required. In case you provide it AppPool with that version will be created and assigned to your application. Otherwise "No Managed Code" value will be used.