This is the first block called in your build pipeline script. You should do things that must happen before the build starts that will run on all environments. My suggestion is to only use this block to get environment configuration using the [[Get-BuildSetting|Build Helper Cmdlets]] cmdlet, and set them as script scoped variables. This will make the settings available to all blocks of your pipeline script.

Another common use of this block is to setup paths as variables needed by the rest of your script.

For example:

```powershell
Init {
  $script:currentDirectory = Get-Location
  $script:myDatabase = Get-BuildSetting MyDatabase
  $script:myWebServer = Get-BuildSetting MyWebServer
}
```