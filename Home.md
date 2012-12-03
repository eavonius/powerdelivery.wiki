PowerDelivery is a Microsoft Team Foundation Server build template and Windows PowerShell framework for Continuous Delivery.

Start by reading [[A background of the project|Background]].

What's included?
----------------

* A TFS build template written in Windows Workflow that strips out all but the basics and calls out to PowerShell to do the heavy lifting.
* A PowerShell script that implements Continous Delivery logic and process needed by any build based on PowerDelivery.
* A default Build script you can start with that includes hooks for the various steps in your build.
* A set of comma-separated files to use for storing the configuration differences between your environments. For instance, your local computer, development, test, and production environment probably use a different database.
* PowerShell cmdlets that [[help with writing builds|build-helper-cmdlets]].
* PowerShell cmdlets that [[perform typical build activities|build-activity-cmdlets]].