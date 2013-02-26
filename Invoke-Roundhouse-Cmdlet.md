The Invoke-Roundhouse cmdlet will run migration scripts on a database using the [[RoundhousE|https://github.com/chucknorris/roundhouse/wiki]] database migration tool. 

In the [[Compile|Compile function]] function of your build, you should copy the directory containing your roundhouse scripts to a subdirectory of the drop location named "Databases". For example, if you had a database named "MyDatabase" you'd have the following directory in TFS with your scripts:

```````
$/MyProject/Databases/MyDatabase
```````

You should copy them in Compile to here:

```````
\\DropLocation\Databases\MyDatabase
```````

where DropLocation above is the result of the [[Get-BuildDropLocation|Build Helper Cmdlets]] function.

**IMPORTANT: Call Invoke-Roundhouse only in the [[Deploy|Deploy function]] function.**

### Example
````````````````
function Init() {
  
  $global:dbServer = Get-BuildSetting DatabaseServer
  $global:dbName   = Get-BuildSetting DatabaseName

  $global:databasesDir     = "$currentDirectory\Databases"
  $global:databasesDropDir = "$dropLocation\Databases"

  # This is the path to the latest production backup on the database server. 
  # You can skip defining this variable and passing the restore parameters 
  # to the cmdlet until you have a build that's been promoted to production 
  # with a released initial database.
  $global:productionBackup = D:\Backups\MyDatabase_Latest.mdf

  # This is the directory where SQL will restore your backup on the database 
  # server. You can skip defining this variable and passing the restore 
  # parameters to the cmdlet until you have a build that's been promoted 
  # to production with a released initial database.
  $global:dataDir = "C:\Program Files\Microsoft SQL Server\110\MSAS11.MSSQLSERVER\MSSQL\Data"
}

function Compile() {
  copy -Recurse -Filter *.* $databasesDir $dropLocation
}

function Deploy() {

  Invoke-Roundhouse -server $dbServer `
                    -database $dbName `
                    -scriptsDir "$databasesDropDir\MyDatabase" `
                    -restorePath $productionBackup `
                    -restoreOptions "MOVE 'MyDatabase' TO '$($dataDir)\$($dbName).mdf', MOVE 'MyDatabase_log' TO '$($dataDir)\$($dbName).ldf', REPLACE, RECOVERY"
}
````````````````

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
string - Optional. A string of options to pass to the RESTORE T-SQL statement performed. Use this to specify for instance the .sql and .log file paths that should be used instead of the ones contained within the backup file.