You can enable a Microsoft Team Foundation Server project to use powerdelivery in under a minute using the included **AddPipeline** utility. This utility allows you to select from one of several included [[templates|templates]] as a starting point, and creates [[builds targeting each environment|building on tfs]] on Team Foundation Server with a PowerShell script for you to automate deployment. You can run this utility multiple times specifying a different name each time to create a delivery pipeline for each software product you wish to deploy independently.

This PowerShell script is [[AddPipeline.ps1|https://github.com/eavonius/powerdelivery/blob/master/AddPipeline.ps1]] located in the root directory you extracted powerdelivery to.

The syntax of this utility is:

``````````````````````````````````````````````````
.\AddPipeline.ps1 -name "MyApp" 
                  -collection "http://your-tfsserver/tfs" 
                  -project "My Project" 
                  -controller "MyController" 
                  -dropFolder "\\SERVER\share"
``````````````````````````````````````````````````

### Parameters

#### -name
Required. The name of the product or component that will be delivered by this pipeline.

#### -template
Optional. The name of a directory within the "Templates" directory of wherever you extracted powerdelivery to. The default is "Blank". A template minimally must have the following files:
``````````````````````````````````````````````````
Build.ps1
BuildLocalEnvironment.csv
BuildCommitEnvironment.csv
BuildTestEnvironment.csv
BuildCapacityTestEnvironment.csv
BuildProductionEnvironment.csv
``````````````````````````````````````````````````
Check out the [[templates page|templates]] for more about which to use.

#### -collection
Required. The URI of the TFS collection to add powerdelivery to.

#### -project
Required. The TFS project to add powerdelivery to.

#### -controller
Required. The name of the TFS build controller the pipeline should use.

#### -dropFolder
Required. The folder compiled assets should go into from the pipeline.

<hr>

Next you'll want to read how to [[kickoff a build|Building on TFS]]