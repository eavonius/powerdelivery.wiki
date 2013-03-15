Since powerdelivery is really just a thin framework over PowerShell, you can use any cmdlets you like. The cmdlets included however are essential to most automation tasks and will greatly reduce the amount of script code you'll  need to write.

The links below point to the source on github. You can get help from within PowerShell after you've installed powerdelivery by typing Get-Help <Command> -detailed. For example:

```powershell
Get-Help Add-Pipeline -detailed
```

<table width="100%">
  <tr valign="top">
    <td>
      <h2>Utilities</h2>
      [[Add-Pipeline|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/Add-Pipeline.ps1]]<br />
      [[Exec]]<br />
      [[Invoke-Powerdelivery]]<br />
    </td>
    <td>
      <h2>Pipeline Script</h2>
      [[Pipeline]]<br />
      [[Init]]<br />
      [[Compile]]<br />
      [[TestUnits]]<br />
      [[SetupEnvironment]]<br />
      [[Deploy]]<br />
      [[TestEnvironment]]<br />
      [[TestAcceptance]]<br />
      [[TestCapacity]]<br />
    </td>
    <td>
      <h2>Build Information</h2>
      [[Get-BuildAppVersion]]<br />
      [[Get-BuildAssets]]<br />
      [[Get-BuildChangeSet]]<br />
      [[Get-BuildCollectionUri]]<br />
      [[Get-BuildDropLocation]]<br />
      [[Get-BuildEnvironment]]<br />
      [[Get-BuildName]]<br />
      [[Get-BuildNumber]]<br />
      [[Get-BuildOnServer]]<br />
      [[Get-BuildRequestedBy]]<br />
      [[Get-BuildSetting]]<br />
      [[Get-BuildTeamProject]]<br />
      [[Get-BuildUri]]<br />
      [[Get-BuildWorkspaceName]]<br />
      [[Publish-BuildAssets]]<br />
      [[Write-BuildSummaryMessage]]<br />
    </td>
    <td>
      <h2>Delivery Modules</h2>
      [[Get-BuildDeliveryModulesFolder]]<br />
      [[Import-DeliveryModule]]<br />
    </td>
  </tr>
  <tr valign="top">
    <td>
      <h2>Compilation</h2>
      [[Invoke-MSBuild]]<br />
      [[Update-AssemblyInfoFiles]]<br />
    </td>
    <td>
      <h2>Environment</h2>
      [[Enable-WebDeploy]]<br />
      [[Invoke-EnvironmentCommand]]<br />
    </td>
    <td>
      <h2>Deployment</h2>
      [[Invoke-Roundhouse]]<br />
      [[Publish-SSAS]]<br />
      [[Set-SSASConnection]]<br />
      [[Start-SqlJobs]]<br />
      [[Stop-SqlJobs]]<br />
    </td>
    <td>
      <h2>Testing</h2>
      [[Invoke-MSTest]]
    </td>
  </tr>
</table>