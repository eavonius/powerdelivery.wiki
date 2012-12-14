The Publish-Roundhouse cmdlet can start one or more sql jobs who's name(s) match the pattern provided. 

### Example
````````````````
Publish-Roundhouse -server "MyDBServer" -database "MyDatabaseName"
````````````````

In the [[Compile|Compile function]] function of your build, you should copy the directory containinig your roundhouse scripts to a subdirectory of the drop location named "Databases". For example, if you had a database named "MyDatabase" you'd have the following directory in TFS with your scripts:

```````
$/MyProject/Databases/MyDatabase
```````

You should copy them in Compile to here:

```````
\\DropLocation\Databases\MyDatabase
```````

where DropLocation above is the result of the [[Get-BuildDropLocation|Build Helper Cmdlets]] function.

Call Publish-Roundhouse only in the [[Deploy|Deploy function]] function.

## Publish-Roundhouse
### Parameters
#### server
string - The name of the SQL server to run scripts against.
#### database
string - The name of the database to run RoundhousE on. Must match the name of a subdirectory of "Databases" in the drop location of the build.