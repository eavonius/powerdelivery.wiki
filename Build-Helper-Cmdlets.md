These are commonly used cmdlets you can call in your modules or build script when working with powerdelivery.

## Get-BuildOnServer
### Returns
boolean - Whether or not the build is occurring on TFS or a local computer.

## Get-BuildName
### Returns
string - The name of this run of the build as shown in TFS.

## Get-BuildAppVersion
### Returns
string - The version of the application with the 4th segment being the TFS changeset number.

## Get-BuildEnvironment
### Returns
string - The environment the build is running against ('Local', 'Commit', 'Test', 'CapacityTest', or 'Production')

## Get-BuildDropLocation
### Returns
string - The UNC path to drop built assets into that you want to retain after the build finishes.

## Get-BuildChangeSet
### Returns
string - The changeset string from TFS (e.g. C3201)

## Get-BuildRequestedBy
### Returns
string - The username of the Active Directory account that requested the build should start.

## Get-BuildTeamProject
### Returns
string - The name of the TFS Team Project this build is contained in.

## Get-BuildWorkspaceName
### Returns
string - The name of the local TFS workspace copy of the source. Useful if you need to perform any TFS operations using the tf.exe command-line utility.

## Get-CollectionUri
### Returns
string - The URI of the TFS Team Collection that contains the project being built.

## Get-BuildUri
### Returns
string - The URI of this specific build run.

## Get-BuildSetting
### Parameters
#### name
string - The name of a setting in the .csv file for the current build's target environment.
### Returns
string - The value that matches the requested setting