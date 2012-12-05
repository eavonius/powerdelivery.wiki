Whenever a build runs, it looks for a file with a name that matches this pattern:

```````````````````````````
[ScriptName][EnvironmentName]Environment.csv
```````````````````````````

where *ScriptName* is the name of the build script (ending in .ps1) and *EnvironmentName* is "Local", "Test", or "Production" for example, depending on the target build environment.

If no argument is provided, this defaults to "Local". All the name/value pairs in the CSV file are loaded and then made available to your script via the [[Get-BuildSetting|Build Helper Cmdlets]] cmdlet.