Since powerdelivery is really just a thin framework over PowerShell, you can use any cmdlets you like. The cmdlets included however are essential to most automation tasks and will greatly reduce the amount of script code you'll  need to write.

The links below point to the source on github. **You can get help from within PowerShell** after you've installed powerdelivery by typing Get-Help [Command] -detailed. For example:

```powershell
Get-Help Add-Pipeline -detailed
```

<table width="100%">
  <tr valign="top">
    <td width="25%">
      <h2>Utilities</h2>
      <p>Create a pipeline, build one, or run an executable.</p>
      [[Add-Pipeline|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Add-Pipeline.ps1]]<br />
      [[Exec|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Exec.ps1]]<br />
      [[Invoke-Powerdelivery|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
    </td>
    <td width="25%">
      <h2>Your Script</h2>
      <p>Provides an "outline" for your script.</p>
      [[Pipeline|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
      [[Init|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
      [[Compile|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
      [[TestUnits|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
      [[SetupEnvironment|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
      [[Deploy|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
      [[TestEnvironment|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Poewrdelivery.ps1]]<br />
      [[TestAcceptance|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
      [[TestCapacity|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Powerdelivery.ps1]]<br />
    </td>
    <td width="25%">
      <h2>Build Information</h2>
      <p>Common information and routines for interacting with the build</p>
      [[Get-BuildAppVersion|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildAppVersion.ps1]]<br />
      [[Get-BuildAssemblyVersion|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildAssemblyVersion.ps1]]<br />
      [[Get-BuildChangeSet|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildChangeSet.ps1]]<br />
      [[Get-BuildCollectionUri|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildCollectionUri.ps1]]<br />
      [[Get-BuildDropLocation|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildDropLocation.ps1]]<br />
      [[Get-BuildEnvironment|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildEnvironment.ps1]]<br />
      [[Get-BuildName|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildName.ps1]]<br />
      [[Get-BuildNumber|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildNumber.ps1]]<br />
      [[Get-BuildOnServer|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildOnServer.ps1]]<br />
      [[Get-BuildRequestedBy|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildRequestedBy.ps1]]<br />
      [[Get-BuildSetting|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildSetting.ps1]]<br />
      [[Get-BuildTeamProject|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildTeamProject.ps1]]<br />
      [[Get-BuildUri|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildUri.ps1]]<br />
      [[Get-BuildWorkspaceName|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildWorkspaceName.ps1]]<br />
      [[Write-BuildSummaryMessage|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Write-BuildSummaryMessage.ps1]]<br />
    </td>
    <td width="25%">
      <h2>Delivery Modules</h2>
      <p>Create a PowerShell module that hooks into powerdelivery enabling reuse</p>
      [[Get-BuildYamlConfig|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildYamlConfig.ps1]]<br />
      [[Import-DeliveryModule|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Import-DeliveryModule.ps1]]<br />
      [[Register-DeliveryModuleHook|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Register-DeliveryModuleHook.ps1]]<br />
    </td>
  </tr>
  <tr valign="top">
    <td width="25%">
      <h2>Compilation</h2>
      <p>Make your code runnable</p>
      [[Invoke-MSBuild|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-MSBuild.ps1]]<br />
      [[Update-AssemblyInfoFiles|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Update-AssemblyInfoFiles.ps1]]<br />
    </td>
    <td width="25%">
      <h2>Environment</h2>
      <p>Configure nodes in which your products will run</p>
      [[Enable-WebDeploy|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Enable-WebDeploy.ps1]]<br />
      [[Invoke-EnvironmentCommand|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-EnvironmentCommand.ps1]]<br />
    </td>
    <td width="25%">
      <h2>Deployment</h2>
      <p>Push your assets to the target environment</p>
      [[Get-BuildAssets|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Get-BuildAssets.ps1]]<br />
      [[Invoke-Roundhouse|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-Roundhouse.ps1]]<br />
      [[Invoke-SSISPackage|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-SSISPackage.ps1]]<br />
      [[Publish-BuildAssets|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Publish-BuildAssets.ps1]]<br />
      [[Publish-SSAS|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Publish-SSAS.ps1]]<br />
      [[Set-SSASConnection|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Set-SSASConnection.ps1]]<br />
      [[Enable-SqlJobs|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Enable-SqlJobs.ps1]]<br />
      [[Disable-SqlJobs|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Disable-SqlJobs.ps1]]<br />
    </td>
    <td width="25%">
      <h2>Testing</h2>
      <p>Make sure everything works!</p>
      [[Invoke-MSTest|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Invoke-MSTest.ps1]]
    </td>
  </tr>
</table>