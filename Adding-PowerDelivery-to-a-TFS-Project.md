You can easily enable a TFS project to use powerdelivery using the included AddBuilds utility. This utility allows you to use a [[template|templates]] as a starting point, puts your new project in TFS source control, and creates TFS [[builds targeting each environment|building on tfs]].

This PowerShell script is [[AddBuilds.ps1|https://github.com/eavonius/powerdelivery/blob/master/AddBuilds.ps1]] located in the root directory you extracted powerdelivery to.

The syntax of this utility is:

``````````````````````````````````````````````````
.\AddBuilds.ps1 -name "MyApp" -tfsCollectionUri "http://your-tfsserver/tfs" -tfsProjectName "My Project" -buildController "MyController"
``````````````````````````````````````````````````

### Parameters

#### -name
Required. The name of your new build.

#### -templateName
Optional. The name of a directory within the "Templates" directory of wherever you extracted powerdelivery to. The default is "Blank". A template minimally must have the following files:
``````````````````````````````````````````````````
Build.ps1
BuildLocalEnvironment.csv
BuildCommitEnvironment.csv
BuildTestEnvironment.csv
BuildDemoEnvironment.csv
BuildCapacityTestEnvironment.csv
BuildProductionEnvironment.csv
``````````````````````````````````````````````````
Check out the [[templates page|templates]] for more about which to use.

#### -tfsCollectionUri
Required. The URI of the TFS collection to add powerdelivery to.

#### -tfsProjectName
Required. The TFS project to add powerdelivery to.

#### -buildController
Required. The name of the TFS build controller the build should use.

<hr>

Next you'll want to read how to [[kickoff a build|Building on TFS]]