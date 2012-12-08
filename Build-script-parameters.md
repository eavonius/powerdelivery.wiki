Your build script must always include the following parameters (which all the templates do for you):

```````````````````````
Param (
  [Switch] $onServer,
  $dropLocation,
  $changeSet,
  $requestedBy,
  $teamProject,
  $workspaceName,
  $environment,
  $buildUri,
  $collectionUri,
  $promotedChangeset
)
```````````````````````

#### $onServer
Never set this property when calling your build script locally with PowerShell. It indicates that the build is running on Team Foundation Server.

#### $dropLocation
Copy any files you need available to you in the [[Deploy|Deploy function]] function and later in the [[Build Action Matrix]] to this directory.

#### $changeSet
The changeset of the TFS build. You can access this value in modules or your main script via the [[Get-BuildChangeSet|Build Helper Cmdlets]] cmdlet.