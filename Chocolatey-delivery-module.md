To use this module, include the following after your **Pipeline** function call:

```powershell
Import-DeliveryModule Chocolatey
```

If you have any packages you need installed by chocolatey to perform your build, by placing them in a **packages.config** file in the same directory as your script, they will be installed on the build server. This is a standard nuget packages file but will run against the chocolatey repository. It is used for example in the [[Roundhouse delivery module]] to install Roundhouse, a database migration tool it is dependent on.