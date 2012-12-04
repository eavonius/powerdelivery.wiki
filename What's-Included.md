* A TFS build template written in Windows Workflow that strips out all but the basics and calls out to PowerShell to do the heavy lifting.

* A PowerShell script that implements Continous Delivery logic and process needed by any build based on PowerDelivery.

* A build script you can start with that includes hooks for the various steps in a build.

* A mechanism for storing environment configuration settings in .csv files. For instance, your local computer, development, test, and production environment probably use a different database.

* PowerShell cmdlets that [[help with writing builds|build-helper-cmdlets]].

* PowerShell cmdlets that [[perform typical build activities|build-activity-cmdlets]].