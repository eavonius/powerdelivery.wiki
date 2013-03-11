PowerDelivery has been tested currently on Microsoft Team Foundation Server 2010 and 2012. Support for 2008 isn't planned but I'd like to get it working with Team Foundation Service Build (Hosted) in the near future.

### Modify the build agent
In single computer installations of TFS this will be the same computer the TFS project collection server is on. In distributed installations this may be a separate VM or computer. 

1. Logon to the build agent computer and follow the instructions on [[installing powerdelivery]].

2. While still on the build agent computer, locate the TFS build agent windows service using the services control panel applet and restart it. This makes the powerdelivery module available to the build agent.