The Invoke-MSBuild cmdlet is used to compile a MSBuild-compatible project or solution. You should always use this cmdlet instead of a direct call to msbuild.exe or existing cmdlets you may have found online when working with powerdelivery. 

This cmdlet provides the following essential continuous delivery features:

1. Updates the version of any AssemblyInfo.cs (or AssemblyInfo.vb) files with the current build version. This causes all of your binaries to have the build number. For example, if your build pipeline's version in the script is set to 1.0.2 and this is a build against changeset C234, the version of your assemblies will be set to 1.0.2.234.

2. Automatically targets a build configuration matching the environment name ("Commit", "Test", or "Production"). Create build configurations named "Commit", "Test", and "Production" with appropriate settings in your projects for this to work. If you don't want this, you'll have to explicitly pass the configuration as a parameter.

3. Reports the status of the compilation back to TFS to be viewed in the build summary. This is important because it allows tests run using mstest.exe to have their run results associated with the compiled assets created using this cmdlet.

#### Example
```powershell
Invoke-MSBuild -projectFile MyProject/MySolution.sln `
               -properties  @{MyCustomProp = SomeValue; MyOtherProp = OtherValue}
```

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