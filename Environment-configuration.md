Whenever a build runs, it looks for a file with a name that matches this pattern:

```````````````````````````
[ScriptName][EnvironmentName]Environment.csv
```````````````````````````

where *ScriptName* is the name of the build script (ending in .ps1) and *EnvironmentName* is "Local", "Test", or "Production" for example, depending on the target build environment.

For example, if your script was named "RecipeManager", powerdelivery would expect to find the following environment configuration files:

```````````````````````````````````````````
RecipeManagerLocalEnvironment.csv
RecipeManagerCommitEnvironment.csv
RecipeManagerTestEnvironment.csv
RecipeManagerCapacityTestEnvironment.csv
RecipeManagerProductionEnvironment.csv
```````````````````````````````````````````

All the name/value pairs in the CSV file are loaded and then made available to your script via the [[Get-BuildSetting|Build Helper Cmdlets]] cmdlet.

If you need a value to be an array or hash, just include a PowerShell array or hash statement in the value of the csv row. You can refer to it as a PowerShell array or hash in your script.