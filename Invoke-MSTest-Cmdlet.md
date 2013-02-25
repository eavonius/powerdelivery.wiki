The Invoke-MSTest cmdlet is used to run unit or acceptance tests using mstest.exe. You should always use this cmdlet instead of a direct call to mstest.exe or existing cmdlets you may have found online when working with powerdelivery. 

This cmdlet provides the following essential continuous delivery features:

1. Automatically targets a test configuration matching the environment name ("Commit", "Test", or "Production"). Create build configurations named "Commit", "Test", and "Production" with appropriate settings in your projects and compile them using the [[Invoke-MSBuild|Invoke MSBuild Cmdlet]] cmdlet for this to work. 

3. Reports the results of the test run back to TFS to be viewed in the build summary.

#### Example
``````````
function Init() {
  $currentDirectory = Get-Location
  $environment      = Get-BuildEnvironment
  $dropLocation     = Get-BuildDropLocation

  $testsDropDir     = Join-Path $dropLocation AcceptanceTests
}

function Compile() {
  # Compile the tests
  Invoke-MSBuild -projectFile MyTests\MyTests.csproj

  # Copy the .vsmdi and .testsettings files to the drop location
  copy "*.vsmdi" $testsDropDir
  copy "*.testsettings" $testsDropDir

  # Copy the compiled test assets to the drop location
  mkdir $testsDropDir | Out-Null
  copy "MyTests\bin\$environment\*.*" $testsDropDir
}

function TestAcceptance() {
  Invoke-MSTest -list 'MyTestList' `
                -vsmdi "$testsDropDir\MyTests.vsmdi" `
                -settings "$testsDropDir\TraceAndTestImpact.testsettings" 
}
``````````

## Invoke-MSBuild
### Parameters
#### projectFile
string - A relative path at or below the script directory that contains an MSBuild project or solution to compile.
#### target
string - Optional. The name of the MSBuild target to invoke in the project file. Defaults to the default target specified within the project file.
#### properties
hash - Optional. A PowerShell hash containing name/value pairs to set as MSBuild properties.
#### toolsVersion
string - Optional. The version of MSBuild to run ("2.0", "3.5", "4.0", etc.). The default is "4.0".
#### verbosity
string - Optional. The verbosity of this MSBuild compilation. The default is "m".
#### buildConfiguration
string - Optional. The default is to use the same as the environment name. Create build configurations named "Commit", "Test", and "Production" with appropriate settings in your projects.
#### flavor
string - Optional. The platform configuration (x86, x64 etc.) of this MSBuild complation. The default is "AnyCPU".
#### ignoreProjectExtensions
string - Optional. A semicolon-delimited list of project extensions (".smproj;.csproj" etc.) of projects in the solution to not compile.
#### dotNetVersion
string - Optional. The .NET version to use for compilation. Defaults to the version specified in the project file(s) being built.