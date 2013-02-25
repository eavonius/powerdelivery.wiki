The Invoke-Roundhouse cmdlet will run migration scripts on a database using the [[RoundhousE|https://github.com/chucknorris/roundhouse/wiki]] database migration tool. 

### Example
````````````````
function Init() {
  
  $dbServer = Get-BuildSetting 'DatabaseServer'
  $dbName = Get-BuildSetting 'DatabaseName'
}

function Deploy() {

  # Get the directory SQL is installed to on the database server
  $dataDir = Invoke-EnvironmentCommand -computer $dbServer -command { HKLM::Software\Microsoft\SQLServer\Key:Value }
  Invoke-Roundhouse -server $dbServer `
                    -database $dbName `
                    -restorePath "\\$dbServer\Backups\MyDatabase_$(Get-Time).mdf"
                    -restoreOptions "MOVE 'MyDatabase' TO '$($dataDir)\$($dbName).mdf', MOVE 'MyDatabase_log' TO '$($dataDir)\$($dbName).ldf', REPLACE, RECOVERY"
````````````````

In the [[Compile|Compile function]] function of your build, you should copy the directory containing your roundhouse scripts to a subdirectory of the drop location named "Databases". For example, if you had a database named "MyDatabase" you'd have the following directory in TFS with your scripts:

```````
$/MyProject/Databases/MyDatabase
```````

You should copy them in Compile to here:

```````
\\DropLocation\Databases\MyDatabase
```````

where DropLocation above is the result of the [[Get-BuildDropLocation|Build Helper Cmdlets]] function.

* IMPORTANT: Call Invoke-Roundhouse only in the [[Deploy|Deploy function]] function.

## Invoke-Roundhouse
### Parameters
#### server
string - The name of the SQL server to run scripts against.
#### database
string - The name of the database to run scripts against.
#### scriptsDir
string - Path to the directory containing Roundhouse migration scripts to run. Should be a subdirectory of your build's drop location.
#### restorePath
string - Optional. Path to a .mdf file (backup) of a database file to restore. Until you have a database in production don't specify this property in your build. Once you have a database in production, if you specify the path to your latest production backup file, this be restored prior to running migration scripts. This allows you to test the changes exactly as they would be applied were the current build released to production.
#### restoreOptions
hash - Optional. A PowerShell hash (name/value pair array) of options to pass to the RESTORE T-SQL statement performed. Use this to specify for instance the .sql and .log file paths that should be used instead of the ones contained within the backup file.