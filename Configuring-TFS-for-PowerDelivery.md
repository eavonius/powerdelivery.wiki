PowerDelivery has only been tested currently on Microsoft Team Foundation Server 2010. Support for 2008 isn't planned but it should work with 2012 and I'd like to get it working with Azure hosted TFS as well.

### Modify the build agent
In single computer installations of TFS this will be the same computer the TFS project collection server is on. In distributed installations this may be a separate VM or computer. 

Make the following modifications on the build agent:

1. Install [[PowerShell 3.0|http://www.microsoft.com/en-us/download/details.aspx?id=34595]] (part of WMF 3.0) if it's not already available on the build agent. 

2. Open an administrative PowerShell module and run the following command:
    ````````````````````````````````````
    Set-ExecutionPolicy RemoteSigned
    ````````````````````````````````````