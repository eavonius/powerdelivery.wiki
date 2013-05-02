The Invoke-SSISPackage cmdlet is used to execute a Microsoft SQL Server Integration Services (SSIS) package. This cmdlet runs dtexec.exe on a remote computer. 

Copy your .dtsx packages to a UNC share within the [[Deploy block]] of your script onto each computer you wish to run packages on.

#### Example
```powershell
Invoke-SSISPackage -package MyPackage.dtsx -server MyServer -packageArgs @{MyCustomArg = SomeValue}
```

## Invoke-SSISPackage
### Parameters
#### package
string - A path local to the remote server the package is being executed on. If you had a UNC share on that server "\\\\MyServer\MyShare" and it was mapped to "D:\Somepath", use "D:\Somepath" here.
#### server
string - The computer name onto which to execute the package. This computer must have PowerShell 3.0 with WinRM installed, and allow execution of commands from the TFS build server and the account under which the build agent service is running.
#### packageArgs
hash - Optional. A PowerShell hash containing name/value pairs to set as package arguments to dtexec.
#### version
string - Optional. The version of dtexec to run ("90", "100", "110" etc.). The default is "110" (SQL Server 2012).