## Invoke-MSBuild($projectFile, $outDir, $properties, $toolsVersion, $verbosity, $buildConfiguration, $flavor, $ignoreProjectExtensions, $dotNetVersion)
### Parameters
#### $projectFile
string - A relative path at or below the script directory that contains an MSBuild project or solution to compile.
#### $outDir
string - A relative path into which compiled assets should be placed that are generated during the build. These assets will be copied to the drop location of the build if the compilation is successful.
##### Default Value
The root of the drop location.