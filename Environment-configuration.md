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

Depending on what type of file you use to store your configuration, you can use the settings differently.

#### Comma Separated Value (.csv) configuration

When using .csv files, you can use the [[Get-BuildSetting|Build Helper Cmdlets]] cmdlet to retrieve values in your script. You must have a name and value header column at the top of the file. For example, if you had the following in your .csv file:

```
Name,Value
Database,MyDB
Server,localhost
```

You can retrieve them with the following PowerShell script:

```powershell
$database = Get-BuildSetting Database
$server = Get-BuildSetting Server
```

#### Yet Another Markup Language (.yml) configuration

When using .yml files the top level (root) settings in your file can be accessed using the [[Get-BuildSetting|Build Helper Cmdlets]] cmdlet.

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
$connectionString = Get-BuildSetting ConnectionString

$database = Get-BuildSetting Database
$server = $database.Server
```

To simulate arrays and nested structes in CSV, you need to use special separators and string parsing. It is for this reason YAML configuration is advised.