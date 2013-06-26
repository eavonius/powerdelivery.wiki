Because PowerDelivery will deploy to your dev, test, and production servers, any of those servers must allow remote PowerShell commands from the build server. You should find out the name of your TFS build server, and the Active Directory domain account your TFS build controller runs under. Then follow these steps on each server being deployed to:

1. Install [[PowerShell 3.0|http://www.microsoft.com/en-us/download/details.aspx?id=34595]] (part of WMF 3.0) if it's not already available on the target environment node. 

2. Open an administrative PowerShell console and enable all scripts (I am purchasing a certificate so you can lock down to signed scripts in the near future):
    ```powershell
    Set-ExecutionPolicy Unrestricted
    ```

3. Download the [[Enable-BuildDeployment|https://github.com/eavonius/powerdelivery/blob/master/PowerDelivery/enable-buildDeployment.ps1]] script to your target environment node.

4. Open an administrative PowerShell console and change directory to where you downloaded the script. Execute it by running the following command:
    ```powershell
    .\enable-buildDeployment.ps1
    ```

NOTE: If you get an error running this command, often the domain account you specified could not be added to the local Administrators group of that target environment computer. You will need to open the "Local Users and Groups" control panel applet and do this manually, but the node is otherwise ready to go.
