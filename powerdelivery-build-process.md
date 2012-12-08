This page describes the process of a build for a single environment (Local, Commit, Test, CapacityTest, or Production).

1. If on TFS, the TFS server calls your build script passing it [[some parameters|build script parameters]]. If you run the script locally, it sets defaults for these parameters.

2. As one of the parameters, the build determines the target environment and loads [[configuration for the environment|environment configuration]] used by the build script. This configuration is a .csv file that contains name/value pairs of settings specific to the environment.

3. The build then begins to call functions in the order described in the [[build action matrix]].

4. First [[Initialize|Initialize method]] is called, where you can use the [[Get-BuildSetting|Build Helper Cmdlets]] function to get the values for your environment and store them as global variables.

5. Next, if running a Local or Commit build, the [[Compile|Compile function]] function is called. Here you should run any compilers and copy their output to the drop location for the build. You can get this path using the [[Get-BuildDropLocation|Build Helper Cmdlets]] cmdlet.

6. [[TestUnits|TestUnits function]] is invoked next but only on a Local or Commit build. Here you should run any tests that run software components through their paces to see if they work as individual units.

7. [[SetupEnvironment|SetupEnvironment function]] is invoked next for all builds and should be used to modify the environment your code runs in. This includes configuration files, web server settings, operating system patches, and anything you need to stand up the environment needed to run.

8. Just after SetupEnvironment (the last function that gets invoked), powerdelivery changes the current working directory of the build to the drop location. Then [[Deploy|Deploy function]] is called and you then deploy the assets there to their target environment. Any files you need available to you must be copied here during Compile. The [[Build Action Cmdlets|Build Activity Cmdlets]] that come with powerdelivery do this for you automatically.

9. Next [[TestEnvironment|TestEnvironment function]] is invoked and should be used to smoke screen what you've deployed. You can ping servers, run unit tests that make sure the environment configuration is right, or whatever else you need to increase the confidence that following the build, the environment is setup right.

10. [[TestAcceptance|TestAcceptance function]] is where you should run any automated acceptance tests you write. Microsoft Coded UI, Cucumber, capybara, or whatever you like can be used here. The main thing to keep in mind to distinguish these from unit tests is that acceptance tests prove what you agreed you'd build during the sprint was delivered, and they usually need the system deployed to work.

11. [[TestCapacity|TestCapacity function]] is the last function to get called, and it will only do so on a build targeting the [[CapacityTest environment|Capacity test environment builds]].

12. If the build succeeded without error, a row is written to the releases database to keep track of what the current build is in each environment.