PowerDelivery has been tested currently on Microsoft Team Foundation Server 2010 and 2012. Support for 2008 isn't planned but I'd like to get it working with Team Foundation Service Build (Hosted) in the near future.

### Modify the build agent
In single computer installations of TFS this will be the same computer the TFS project collection server is on. In distributed installations this may be a separate VM or computer. 

Make the following modifications on the build agent:

1. Install [[PowerShell 3.0|http://www.microsoft.com/en-us/download/details.aspx?id=34595]] (part of WMF 3.0) if it's not already available on the build agent. 


3. Install [[chocolatey|http://chocolatey.org/]].

2. Open an administrative PowerShell module and run the following commands:
    ````````````````````````````````````
    Set-ExecutionPolicy RemoteSigned
    ````````````````````````````````````

4. Install powerdelivery from a administrative command prompt:

```
cinst powerdelivery
```