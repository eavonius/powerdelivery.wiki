The Publish-SSAS cmdlet will deploy a SQL analysis services .asdatabase file to a server. 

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