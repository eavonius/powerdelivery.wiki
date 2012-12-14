The Publish-Roundhouse cmdlet can start one or more sql jobs who's name(s) match the pattern provided. 

### Example
````````````````
Publish-Roundhouse -server "MyDBServer" -databaseName "MyDatabaseName"
````````````````

## Publish-Roundhouse
### Parameters
#### server
string - The name of the SQL server to run scripts against.
#### databaseName
string - The name of the database to run Roundhouse on.