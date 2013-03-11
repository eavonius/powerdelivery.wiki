This page describes the process of a powerdelivery script when it is run targeting a single environment (Local, Commit, Test, CapacityTest, or Production).

1. If you queued your build on Team Foundation Server, the server starts your build by calling the [[Invoke-Powerdelivery|Invoke Powerdelivery cmdlet]] cmdlet passing it your build script's path and [[some parameters|build script parameters]]. If you run the script locally, you only need to provide the build script to this cmdlet.

2. Powerdelivery determines the target environment and loads [[configuration|environment configuration]] for it for use by the build. This configuration is a .csv file that contains name/value pairs of settings specific to the environment.

3. The build then begins to call code blocks in your script in the order described in the [[environment block matrix]].

4. First [[Init|Initblock]] is called, where you can use the [[Get-BuildSetting|Build Helper Cmdlets]] function to get the values for your environment and store them as script variables.

5. Next, if running a Local or Commit build, the [[Compile|Compile block]] block is called. Here you should run any compilers and copy their output to the drop location for the build. You can get this path using the [[Get-BuildDropLocation|Build Helper Cmdlets]] cmdlet.

6. [[TestUnits|TestUnits block]] is invoked next but only on a Local or Commit build. Here you should run any tests that run software components through their paces to see if they work as individual units.

7. [[SetupEnvironment|SetupEnvironment block]] is invoked next for all builds and should be used to modify the environment your code runs in. This includes configuration files, web server settings, operating system patches, and anything you need to stand up the environment needed to run.

8. When the [[Deploy|Deploy block]] is called you should deploy the assets in the drop location to their target environment. Any files you need available to you must be copied here during Compile.

9. Next the [[TestEnvironment|TestEnvironment block]] is invoked and should be used to smoke screen what you've deployed. You can ping servers, run unit tests that make sure the environment configuration is right, or whatever else you need to increase the confidence that following the build, the environment is setup right.

10. [[TestAcceptance|TestAcceptance block]] is where you should run any automated acceptance tests you write. Microsoft Coded UI, Cucumber, capybara, or whatever you like can be used here. The main thing to keep in mind to distinguish these from unit tests is that acceptance tests prove what you agreed you'd build during the sprint was delivered, and they usually need the system deployed to work.

11. [[TestCapacity|TestCapacity block]] is the last block to get called, and it will only do so on a build targeting the [[CapacityTest environment|Capacity test environment builds]].