The Start-SqlJobs cmdlet can start one or more sql jobs who's name(s) match the pattern provided. 

### Example
````````````````
Start-SqlJobs -serverName "MyServer" -jobs "Purchasing*"
````````````````

## Start-SqlJobs
### Parameters
#### $serverName
string - The SQL server name of the SQL instance to start jobs on.
#### $jobs
string - The name of the job(s) to start. You can use wildcards or a single name.