The Invoke-MSBuild cmdlet is used to compile a MSBuild-compatible project or solution. You should always use this cmdlet instead of a direct call to msbuild.exe or existing cmdlets you may have found online when working with powerdelivery. 

This cmdlet provides the following essential continuous delivery features:

1. Updates the version of any AssemblyInfo.cs (or AssemblyInfo.vb) files with the current build version.
2. Reports the status of the compilation back to TFS to be viewed in the summary window.
3. Deploys output from compiled projects into the drop location of the build. This is required to allow assets to be promoted from your Commit, to Test, and then Production environment.

## Invoke-MSBuild
### Parameters
#### $projectFile
string - A relative path at or below the script directory that contains an MSBuild project or solution to compile.
#### $outDir (optional)
string - A relative path into which compiled assets should be placed that are generated during the build. These assets will be copied to the drop location of the build if the compilation is successful. The default value is the root of the drop location.
#### $properties (optional)
hash - A PowerShell hash containing name/value pairs to set as MSBuild properties.
#### $toolsVersion (optional)
string - The version of MSBuild to run ("2.0", "3.5", "4.0", etc.). The default is "4.0".
#### $verbosity (optional)
string - The verbosity of this MSBuild compilation. The default is "m".
#### $buildConfiguration (optional)
string - The build configuration ("Debug", "Release" etc.) of this MSBuild complation. The default is "Debug".
#### $flavor (optional)
string - The platform configuration (x86, x64 etc.) of this MSBuild complation. The default is "x86".
#### $ignoreProjectExtensions (optional)
string - A semicolon-delimited list of project extensions (".smproj;.csproj" etc.) of projects in the solution to not compile.
#### $dotNetVersion (optional)
string - The .NET version to use for compilation. Defaults to the version specified in the project file(s) being built.