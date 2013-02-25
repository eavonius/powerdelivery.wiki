This function is only called on [[Commit|Commit environment builds]] or [[Local|Local Environment builds]] builds. You should run any tools or compilers necessary to create the software assets you will deploy to your environments.

Any files you need to do deployment that are part of your source must be copied to the drop location. You can get this directory (a UNC path) from calling the [[Get-BuildDropLocation|Build Helper Cmdlets]] function.

For example, in the script below, any files output from the "MyProject" solution after compilation (like .dll, .exe, or other files) are copied to the the "Binaries" subdirectory of the drop location for deployment.

``````````````````````````````````````
function Initialize() {
  $currentDirectory = Get-Location
  $dropLocation     = Get-BuildDropLocation
  $environment      = Get-BuildEnvironment

  $projectDir      = Join-Path -Path $currentDirectory -ChildPath MyProject
  $binariesDropDir = Join-Path -Path $dropLocation -ChildPath Binaries
}
function Compile() {
  Invoke-MSBuild -project "$projectDir\MyProject.sln"
  mkdir -Force $binariesDropDir | Out-Null
  copy "$projectDir\MyProject\bin\$environment\MyProject.dll" $binariesDropDir
}
``````````````````````````````````````