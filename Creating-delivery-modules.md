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

4. Call [[Register-DeliveryModuleHook]] to hook any delivery pipeline functions you wish to extend the behavior of. For example, to have your module's code execute before the [[Compile block]], put this code inside your module's Initialize function:

   ```powershell
   Register-DeliveryModuleHook 'PreCompile' {
      # Put your code here to do things prior to compilation
   }
   ```

### Using your module
1. Import the module to use it at the top of a delivery script. For example, to use the MSBuild module (which will automatically build projects configured in the MSBuild YAML configuration section if present):

   ```powershell
   Import-DeliveryModule MSBuild
   ```

2. A common use of modules is to perform actions based on configuration included in the [[Environment configuration]] file. General environment-specific settings for the build will be in the *Settings* section, and you can put your own settings for your module in a section named after it. The example environment configuration file below shows an example where the MSBuild module is configured to build two projects:

   ```yaml
   MSBuild:
      WebSite:
         ProjectFile: MyWebSite\MyWebSite.proj
      AcceptanceTests:
         ProjectFile: MyWebSite.Acceptance\MyWebSite.Acceptance.proj
   ```
