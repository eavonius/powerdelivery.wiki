PowerDelivery has only been tested currently on Microsoft Team Foundation Server 2010. Support for 2008 isn't planned but it should work with 2012 and I'd like to get it working with Azure hosted TFS as well.

### Modify the build agent
In single computer installations of TFS this will be the same computer the TFS project collection server is on. In distributed installations this may be a separate VM or computer. 

Make the following modifications on the build agent:

1. Install [[PowerShell 3.0|http://www.microsoft.com/en-us/download/details.aspx?id=34595]] (part of WMF 3.0) if it's not already available on the build agent. 

2. Open an administrative PowerShell module and run the following command:
    ````````````````````````````````````
    Set-ExecutionPolicy RemoteSigned
    ````````````````````````````````````

3. Create a SQL 2008 or greater database on a server somewhere that is accessible to your TFS server on the network. A recommended name is "PipelineBuilds". Run [[the included script|https://github.com/eavonius/powerdelivery/blob/master/SQL/CreateReleasesTable.sql]] to create the Releases table in that database. PowerDelivery uses this table to keep track of builds that have progressed through their environments.

4. Give database permissions to the SQL 2008 database you added the database in step 3 to the user account your TFS build agent service runs under. Do this by opening the services control panel applet and finding the service called "TFS Build Agent" and looking at the account it uses.