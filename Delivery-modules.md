For some delivery automation tasks, writing code in your script will be necessary to have complete control over its execution and to perform product-specific logic. However, there are many cases where some code that performs a delivery activity happens many times, and reusing this code is necessary to simplify your script. 

Delivery modules provide a solution to this by letting you add configuration to your YAML or CSV files that drives some PowerShell instead of calling it directly. You can create your own delivery modules by creating PowerShell modules that hook into the various [[blocks|Environment block matrix]] along the delivery pipeline to perform activities. For instance, you might want your code to execute during the Compile block. You then make these modules available by appending the directory containing them to the PSMODULEPATH system environment variable. Powerdelivery includes the modules listed below, and you can [[create your own|Creating Delivery Modules]]. The easiest way to deploy delivery modules is by creating a Chocolatey package with a NuGet dependency on the .nuget file on powerdelivery.

[[Chocolatey|Chocolatey Delivery Module]]<br />
[[MSBuild|MSBuild Delivery Module]]<br />
[[WebDeploy|WebDeploy Delivery Module]]<br />
[[Roundhouse|Roundhouse Delivery Module]]<br />