Here is where you will setup the computer, virtual machine, or perhaps cloud hosting where your build will be deployed in the [[Deploy|Deploy block]] block that follows this one.

You can initialize a node on your network (server or VM) using msinstaller, system center, or puppet. You can also set environment variables, configure IIS, or do anything else necessary. Try to start with a base OS image with just the middleware you'd need that takes a long time to install (for instance, SQL server) preinstalled.

Make all your other modifications in this block.

```powershell
Init {
  $script:myEnvVarValue = Get-BuildSetting -Name MyEnvVarValue
  $script:myServer = Get-BuildSetting -Name MyServer
}

SetupEnvironment {
  $setMyEnvVar = @"
    [Environment]::SetEnvironmentVariable('MyEnvVar', '$myEnvVarValue', 'Machine');
    `$ENV:MyEnvVar = '$myEnvVarValue'
    "@
    Invoke-EnvironmentCommand $myServer $setMyEnvVar 
}
```

### Common things to do in this block

* Set environment variables
* Give permissions to users
* Install OS software components