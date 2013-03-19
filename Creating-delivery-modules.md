To create a delivery module: 

1. Create a PowerShell module (.psm1 file) named [Module]DeliveryModule in a directory with the same name. For example, the included MSBuild delivery module is in the following relative location:

   ```
   MSBuildDeliveryModule\MSBuildDeliveryModule.psm1
   ```

2. Add the directory *containing* this directory to the PSMODULEPATH path. If you want to distribute your module with chocolatey, refer to the chocolatelyInstall.ps1 script included with powerdelivery. This script updates your PSMODULEPATH environment variable with the directory chocolatey installed your module to.

3. Add a function Initialize-[Module]DeliveryModule at the top of your module. This function will be invoked when your module is first loaded into a delivery script. For example, the included MSBuild delivery module declares the following function:

```powershell
function Initialize-MSBuildDeliveryModule {
}
```