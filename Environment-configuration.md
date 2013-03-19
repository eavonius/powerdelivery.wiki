A key part of continuous delivery is feeling confident your deployment will work in your development, test, and production environments consistently. Powerdelivery uses environment configuration files to allow you to write one script, and use configuration files to keep the differences between environments. This helps instill confidence in deployment since the script is where the complexity lies and it is consistent regardless of the target environment. 

### How configuration files are loaded

Whenever a build runs, it looks for a file with a name that matches this pattern:

```
[ScriptName][EnvironmentName]Environment
```

where *ScriptName* is the name of the build script (ending in .ps1) and *EnvironmentName* is "Local", "Test", or "Production" for example, depending on the target build environment. You can use comma separated (.csv) files, or Yet Another Markup Language (.yml) files.

For example, if your script was named "RecipeManager", powerdelivery would expect to find the following environment configuration files:

```
RecipeManagerLocalEnvironment.yml
RecipeManagerCommitEnvironment.yml
RecipeManagerTestEnvironment.yml
RecipeManagerCapacityTestEnvironment.yml
RecipeManagerProductionEnvironment.yml
```

### Retrieving values from configuration files

All the name/value pairs in the CSV file, or the "root" (top level) YAML settings are loaded and then made available to your script via the [[Get-BuildSetting|Build Helper Cmdlets]] cmdlet.

For example if the file RecipeManagerLocalEnvironment.yml contained the following:

```yaml
Settings:
  ConnectionString: Initial Catalog=MyDatabase;Server=localhost;Trusted Connection=yes
  Database: 
    Server: localhost
    Name: MyDatabase
```

You can retrieve these values using the included **Get-BuildSetting** cmdlet like so:

```powershell
$database = Get-BuildSetting Database
$server = $database.Server

$connectionString = Get-BuildSetting ConnectionString
```

To simulate arrays and nested structes in CSV, you need to use special separators and string parsing. It is for this reason YAML configuration is advised.