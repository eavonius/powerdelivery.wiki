The Publish-SSAS cmdlet will deploy a SQL analysis services .asdatabase file to a server. 

You should copy the .asdatabase from the drop location of your build to a UNC share on the SSAS server prior to running this command. Use a path to the .asdatabase that is local on the SSAS server.

### Example
````````````````
Publish-SSAS $computer "MyServer" `
             $tabularServer "MyServer\INSTANCE" `
             $asDatabase "MyProject\bin\Debug\MyModel.asdatabase"
````````````````

## Publish-SSAS
### Parameters
#### $computer
string - The computer running SSAS.
#### $tabularServer
string - The server name of the SSAS instance.
#### $asDatabase
string - The .asdatabase file to deploy.
#### $version
string - Optional. The version of SQL to use. Default is "11.0"

## Requirements
The Analysis Services Deployment utility must be installed on the server to deploy to and allow remote PowerShell connections from the build server.