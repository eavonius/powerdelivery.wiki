After [[downloading the latest version of powerdelivery|https://github.com/eavonius/powerdelivery/archive/master.zip]] and extract it into a directory on your computer, look in the *Templates* subdirectory and find a type of build that most closely matches your project. If you have several of these it's easiest to create a TFS project for each one and have them have their own builds, or have several builds in the same TFS project which can get messier.

You can also use a template as a starting point and manually read the scripts for the other templates, adding features from them to the first. You'll want to follow the following steps for each unique build you have.

1. Add [[the included build process template|https://github.com/eavonius/powerdelivery/blob/master/BuildProcessTemplates/PowerDeliveryTemplate.xaml]] to the *$/BuildProcessTemplates* path in source control for a TFS project you've created that you want to use with powerdelivery.

2. Download a copy of the [[PSake PowerShell extension|https://github.com/psake/psake/archive/master.zip]] and place it into the PowerShellModules directory included with powerdelivery.

3. Add the entire PowerShellModules directory included with powerdelivery (including PSake) to the root of the source control (e.g. as *$/PowerShellModules*) for the same TFS project from step 2.

4. Copy all the files from a directory within the $Templates subdirectory of wherever you extracted powerdelivery to into the root of the TFS project's source control. 

5. Rename the default name (e.g. *Build.ps1*) for the build script of the template you're using to a more short name that matches your project. For example, you might rename it to "MyApp.ps1".

6. Rename the environment configuration files so that the part of the name before the environment it is for matches the name you chose in step 5. For example:

-----------------------------------------------------------------
BuildLocalEnvironment.csv -> MyAppLocalEnvironment.csv
BuildCommitEnvironment.csv -> MyAppCommitEnvironment.csv
BuildTestEnvironment.csv -> MyAppTestEnvironment.csv
BuildProductionEnvironment.csv -> MyAppProductionEnvironment.csv
-----------------------------------------------------------------

6. Create a new build in TFS for your project named "Commit". When selecting a build template, create a new one based off the PowerDelivery.xaml and name it CommitTemplate.xaml.
7. Configure the build properties for your new Commit build by pointing the "PowerShellScriptPath" property to Build.ps1 and setting the "Environment" property to "Commit".
8. Create a new SQL server database and give full access to it to the account your TFS build will run under. See your administrator or whoever setup TFS if you need to figure this out.
9. Configure the "PipelineDBConnectionString" property in your Commit build by providing the connection string to the database you just created. 
10. Repeat steps 6 through 9 above for the other environments, reusing the same SQL pipeline database (only create the database once, set the property though for each build).

You should now proceed to read about [[writing builds]] using the build you just created.