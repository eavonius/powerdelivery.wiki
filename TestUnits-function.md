Here you should run any automated unit test commands such as MSTest.exe. If you do use MSTest, you can associate your test run with a project you compiled using the [[Invoke-MSBuild|Invoke MSBuild cmdlet]] cmdlet as is demonstrated below.

`````````````````````````````````````````
function Compile() {
  Invoke-MSBuild -project "MyProject/MyProject.sln" -outdir "MyProject" -flavor "Debug" -buildConfiguration "AnyCPU"
}
function TestUnits() {
  Exec {
    mstest /testmetadata:"MyProject/MyTests.vsmdi" `
           /resultsfile:"MyProject/Results.trx" `
           /testlist:"My Tests" `
           /teamproject:"$(Get-BuildTeamProject)" `
           /publish:"$(Get-BuildCollectionUri)" `
           /flavor:Debug `
           /platform:AnyCPU `
           /publishbuild:"$(Get-BuildName)" `
           /publishresultsfile:"MyProject/Results.trx" `
  }
}
`````````````````````````````````````````