Here is where you will setup the computer, virtual machine, or perhaps cloud hosting where your build will be deployed in the [[Deploy|Deploy function]] function that follows this one.

You can initialize a node on your network (server or VM) using msinstaller, system center, or puppet. You can also set environment variables, configure IIS, or do anything else necessary. Try to start with a base OS image with just the middleware you'd need that takes a long time to install (for instance, SQL server) preinstalled.

Make all your other modifications in this function.

```````````````````````````````````````````````
function Initialize() {
  $global:myEnvVarValue = Get-BuildSetting -Name "MyEnvVarValue"
  $global:myServer = Get-BuildSetting -Name "MyServer"
}
function SetupEnvironment() {
  $setMyEnvVar = @"
    [Environment]::SetEnvironmentVariable('MyEnvVar', '$myEnvVarValue', 'Machine');
    `$ENV:MyEnvVar = '$myEnvVarValue'
"@
    Invoke-EnvironmentCommand -server $myServer -command $setMyEnvVar 
}
```````````````````````````````````````````````

### Common things to do in this function

#### Set environment variables
#### Give permissions to users
#### Install OS software components