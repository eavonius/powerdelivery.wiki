Depending on the environment the build is targeting, a sequence of functions in your build script are called that 
you will write PowerShell statements in to do the automation. The matrix below shows the order of these functions and 
which are called in each environment.

<table>
  <tr>
    <th>Function</th><th>Local</th><th>Commit</th><th>Demo</th><th>UAT</th><th>CapacityTest</th><th>Production</th>
  </tr>
  <tr>
    <td>Compile</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>  
  </tr>
  <tr>
    <td>SetupEnvironment</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>TestEnvironment</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>Deploy</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>TestUnits</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>TestAcceptance</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>TestCapacity</td><td>No</td><td>No</td><td>No</td><td>No</td><td>Yes</td><td>No</td>
  </tr>
</table>

At the end of a successful build on the server (any build other than Local) a row is written to the PipelineDatabase to 
keep track of what the current TFS build changeset is deployed to that environment. The included SQL Reporting Services 
report can be used to view which changesets are currently in each environment and can be easily added to the homepage 
of your TFS project portal.