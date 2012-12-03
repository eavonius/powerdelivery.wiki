The Invoke-MSBuild cmdlet is used to compile a MSBuild-compatible project or solution. You should use this over a direct call to msbuild.exe or existing cmdlets. This cmdlet will also update the version of any AssemblyInfo.cs (or AssemblyInfo.vb) files with the current build version and also report the status of the compilation back to TFS.

## Invoke-MSBuild($projectFile, $outDir, $properties, $toolsVersion, $verbosity, $buildConfiguration, $flavor, $ignoreProjectExtensions, $dotNetVersion)
### Parameters
#### $projectFile
string - A relative path at or below the script directory that contains an MSBuild project or solution to compile.
#### $outDir (optional)
string - A relative path into which compiled assets should be placed that are generated during the build. These assets will be copied to the drop location of the build if the compilation is successful. The default value of this parameter is the root of the drop location.