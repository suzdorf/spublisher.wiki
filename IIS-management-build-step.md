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
### Virtual directories?

You can convert an application to virtual directory. To do this you have to add _IsVirtualDirectory_ property to application and set it to true. By default it is set to false.

### OK, I can add any amount of applications and virtual directories to the site. That is fine. But what if I want to add another application or virtual directory to the application?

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

### I need to host my site via https!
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
### "Name"
Both _Site_ and _Application_ obects contain this property. This property is required and is responsible for the actual name of the application, the site or the virtual directory. You can check that name in IIS Manager. Also this property is responsible for the url path of each application. So, in the examples above the url path for application with "api" name will be http://site/api.

As for the site object this property reflects the url of the site only by default if _Bindings_ property is missing. Otherwise the url will be as it mentioned in bindings.
















 

- **"Path"** parameter

In this parameter you provide a storage path to the folder of you application. You can specify a relative path. 

```

{
  "BuildSteps": [
    {
      ...
      "Applications": [
        {
          ...
          "Path": "..\\SrcPath",
          ...
        }
      ]
    }
  ]
}

```

This parameter is required. 

- **"Applications"** parameter

In this parameter you provide an array of the appilications which application, site or virtual directory contains.

```

{
  "BuildSteps": [
    {
      ...
      "Applications": [
        {
          ...
          "Applications": [
            {...},
            {...},
            {
              ...
              "Applications": [
              ]
            }
          ]
          ...
        }
      ],
      ...
    }
  ]
}


```

This parameter is not required. 


- **"AppPoolName"** parameter

In this parameter you provide an application pool name which you want to use for an application. If an application pool with the provided name does not exists spublisher will create apppool with that name.

```

{
  "BuildSteps": [
    {
      ...
      "Applications": [
        {
          ...
          "AppPoolName": "YourAppPoolName",
          ...
        }
      ]
    }
  ]
}

```

This parameter is not required. If you do not provide it for a root appilication "DefaultAppPool" will be used. If you don't provide it for a nested application site level application pool will be used.

- **"ManagedRuntimeVersion"** parameter

You should specify this parameter in case you want to deploy a .NET Framework asp.net application. Add "v4.0" or "v2.0" values to that parameter depending on .NET Framework version you want to use. 

```

{
  "BuildSteps": [
    {
      ...
      "Applications": [
        {
          ...
          "ManagedRuntimeVersion": "v4.0",
          ...
        }
      ]
    }
  ]
}

```

This parameter is not required. In case you provide it AppPool with that version will be created and assigned to your application. Otherwise "No Managed Code" value will be used.

- **"IsVirtualDirectory"** parameter

You should specify this parameter in case you want to create a virtual directory.

```

{
  "BuildSteps": [
    {
      ...
      "Applications": [
        {
          ...
          "IsVirtualDirectory": true,
          ...
        }
      ]
    }
  ]
}

```

This parameter is not required. By default the value is "false".