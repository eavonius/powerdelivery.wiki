For some delivery automation tasks, writing code in your script will be necessary to have complete control over its execution and to perform product-specific logic. However, there are many cases where some code that performs a delivery activity happens many times, and reusing this code is necessary to simplify your script. 

Delivery modules provide a solution to this by allowing you to create PowerShell modules that hook into the various [[blocks|Environment block matrix]] along the delivery pipeline to perform activities. You make these modules available by appending the directory containing them to the PSMODULEPATH system environment variable. Powerdelivery includes the modules listed below, and you can [[create your own|Creating Delivery Modules]].

[[Chocolatey|Chocolatey Delivery Module]]<br />
[[MSBuild|MSBuild Delivery Module]]<br />
[[WebDeploy|WebDeploy Delivery Module]]<br />
[[Roundhouse|Roundhouse Delivery Module]]<br />