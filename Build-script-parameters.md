Your build script must always include the following parameters (which all the templates do for you). You should never set these parameters when running the build locally on your computer.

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

#### $requestedBy
The username of the account that queued the build on TFS, or your local account when running the script locally.

#### $teamProject
The name of the TFS project this build script is contained within.

#### $workspaceName
The name of the temporary copy (workspace) of source code available to your build script. If you need to perform version control operations in your build, call the [[Get-BuildWorkspaceName|Build Helper Cmdlets]] cmdlet.

#### $environment
One of the following - "Local", "Commit", "Test", "CapacityTest", or "Production". Never set this value directly when running locally.

#### $buildUri
The URI of this instance of the build. Useful if you need to use the TFS API in your script to modify details of the build for any reason.

#### $collectionUri
The URI of the TFS server hosting the project containing your build script. 

#### $promotedChangeset
Optional on "Local" or "Commit" environment builds. Must be the changeset of an existing successful "Commit" build for "Test" or "CapacityTest" builds. Must be the changeset of an existing successful "Test" build that has been marked as accepted in "Production" builds.