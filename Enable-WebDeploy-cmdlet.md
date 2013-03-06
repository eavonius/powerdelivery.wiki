The Enable-WebDeploy cmdlet is used to configure an IIS website for deployment. 

#### Example
```powershell
Enable-WebDeploy -webComputer 'MyWebServer' -webDeployDir 'C:\Program Files\Microsoft Web Deploy v3' `
                 -webSite 'MySite' -webPort '8080' -webPassword '3F#g&jKl'
```

## Enable-WebDeploy
### Parameters
#### webComputer
string - The name of the computer to enable web deployment for. Must be Windows Server running IIS 7 or greater, with Web Deploy 3.0 and "Recommended Host Configuration" setup using Microsoft Platform Installer.
#### webDeployDir
string - The directory on the web server computer into which Web Deploy 3 is installed. You can use a remote powershell command to read this out of the registry of the remote computer if your different enviroments have installed it in different locations. 
#### webSite
string - The name of the website to create. A corresponding application pool with the same name will also be created.
#### webPort
string - The port the website should run on. Must not be an existing port in use on the server.
#### webPassword
string - A user account will be created on the server that will allow deployment to it named after the website. This paramter specifies the password of that account.
#### runtimeVersion
string - Optional. The version of .NET the application pool should be created with. Defaults to '4.0'.