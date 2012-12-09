This function is only called on Commit or Local builds. You should run any tools or compilers necessary to create the software assets you will deploy to your environments. Those assets need to be copied before this function ends to the drop location of your build. You can get this directory (a UNC path) from calling the [[Get-BuildDropLocation|Build Helper Cmdlets]] function.

Any files you need to do deployment that are part of your source, but not output as part of MSBuild or other compiles, must be copied to the drop location.

For example, in the script below, any files output from the "MyProject" solution after compilation (like .dll, .exe, or other files) will be available in the "MyProject" subdirectory of the drop location for deployment.

``````````````````````````````````````
function Initialize() {
  $currentDirectory = Get-Location
  $dropLocation = Get-BuildDropLocation
}
function Compile() {
  $projectDir = Join-Path -Path $currentDirectory -ChildPath "MyProject"
  Invoke-MSBuild -project "$projectDir\MyProject.sln" -outdir "MyProject"
}
``````````````````````````````````````