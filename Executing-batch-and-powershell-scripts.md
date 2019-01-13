### Objective

Execute powershell and batch files.

### Project structure

```
rootfolder/
|--spublisher.json
|--script.bat
|--script.ps1

```

### Configuration file

```
{
  "BuildSteps": [
    {
      "Name": "Execute scripts",
      "Type": "cmd",
      "Commands": [
        "call script.bat",
	"powershell -executionPolicy bypass -file \"script.ps1\""
      ]
    }
  ]
}

```
### Result
The files _script.ps1_ and _script.bat_ have been executed