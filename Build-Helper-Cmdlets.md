These are cmdlets you can call in your modules or main script when working with PowerDelivery.

## Get-BuildOnServer
### Parameters
None.
### Returns
Whether or not the build is occurring on TFS or a local computer.

function Get-BuildAppVersion() {
    return $global:pdlvry_buildAppVersion;
}

function Get-BuildEnvironment() {
    return $global:pdlvry_environment
}

function Get-BuildDropLocation() {
    return $global:pdlvry_dropLocation
}

function Get-BuildChangeSet() {
    return $global:pdlvry_changeSet
}

function Get-BuildRequestedBy() {
    return $global:pdlvry_requestedBy
}

function Get-BuildTeamProject() {
    return $global:pdlvry_teamProject
}

function Get-BuildWorkspaceName() {
    return $global:pdlvry_workspaceName
}

function Get-CollectionUri() {
    return $global:pdlvry_collectionUri
}

function Get-BuildUri() {
    return $global:pdlvry_buildUri
}

function Get-BuildSetting($name) {
	ForEach ($envVar in $global:pdlvry_envConfig) {
		if ($envVar.Name -eq $name) {
			return $envVar.Value
		}
	}
	
	throw "Couldn't find build setting '$name'"
}