The Stop-SqlJobs cmdlet can stop one or more sql jobs who's name(s) match the pattern provided. 

If any job is found to be running, it will remain started and any other stopped services will be restarted.

### Example
````````````````
Stop-SqlJobs -serverName "MyServer" -jobs "Purchasing*"
````````````````

## Stop-SqlJobs
### Parameters
#### $serverName
string - The SQL server name of the SQL instance to stop jobs on.
#### $jobs
string - The name of the job(s) to stop. You can use wildcards or a single name.