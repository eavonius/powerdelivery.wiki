The Invoke-MSTest cmdlet is used to run unit or acceptance tests using mstest.exe. You should always use this cmdlet instead of a direct call to mstest.exe or existing cmdlets you may have found online when working with powerdelivery. 

This cmdlet provides the following essential continuous delivery features:

1. Automatically targets a test configuration matching the environment name ("Commit", "Test", or "Production"). Create build configurations named "Commit", "Test", and "Production" with appropriate settings in your projects and compile them using the [[Invoke-MSBuild|Invoke MSBuild Cmdlet]] cmdlet for this to work. 

3. Reports the results of the test run back to TFS to be viewed in the build summary.

**IMPORTANT**: You can call Invoke-MSTest in the [[TestUnits|TestUnits function]] or [[TestAcceptance|TestAcceptance function]] function.

#### Example
``````````
function Init() {
  $globals:currentDirectory = Get-Location
  $globals:environment      = Get-BuildEnvironment
  $globals:dropLocation     = Get-BuildDropLocation

  $globals:testsDropDir     = Join-Path $dropLocation AcceptanceTests
}

function Compile() {
  # Compile the tests
  Invoke-MSBuild -projectFile MyTests\MyTests.csproj

  # Copy the .vsmdi and .testsettings files to the drop location
  copy MyTests.vsmdi $testsDropDir
  copy TraceAndTestImpact.testsettings $testsDropDir

  # Copy the compiled test assets to the drop location
  mkdir $testsDropDir | Out-Null
  copy "MyTests\bin\$environment\*.*" $testsDropDir
}

function TestAcceptance() {
  Invoke-MSTest -list     MyTestList `
                -results  AcceptanceTests\MyTests.Results.trx `
                -vsmdi    AcceptanceTests\MyTests.vsmdi `
                -settings AcceptanceTests\TraceAndTestImpact.testsettings
}
``````````

## Invoke-MSTest
### Parameters
#### list
string - The name of a test list in the file specified by the **vsmdi** parameter. Tests in this list will be run.
#### results
string - A path relative to the drop location (retrieved via [[Get-BuildDropLocation|Build Helper Cmdlets]]) of a test run results file (.trx) to store results in.
#### vsmdi
string - A path relative to the drop location of the tests metadata (.vsmdi) file to use.
#### settings
string - A path relative to the drop location of the test settings (.testsettings) file to use.
#### platform
platform - Optional. The platform configuration (x86, x64 etc.) of the project compiled using [[Invoke-MSBuild|Invoke MSBuild Cmdlet]] containing the tests that were run. The default is "AnyCPU".