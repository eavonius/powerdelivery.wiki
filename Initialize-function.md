This is the first function called in your build pipeline script. You should do things that must happen before the build starts that will run on all environments. My suggestion is to only use this function to get environment configuration using the [[Get-BuildSetting|Build Helper Cmdlets]] cmdlet, and set them as script scoped variables. This will make the settings available to all functions of your script.

For example:

```powershell
Init {
  $script:currentDirectory = Get-Location
  $script:myDatabase = Get-BuildSetting -Name 'MyDatabase'
  $script:myWebServer = Get-BuildSetting -Name 'MyWebServer'
}
```