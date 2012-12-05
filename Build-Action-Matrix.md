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

### Pre/Post functions

In addition to the above functions, you may also add a function with the same name starting with "Pre" and "Post" as needed if you need something to happen before or after a step, but only when it occurs. For example you can add a **PreCompile** and/or **PostCompile** function to your script and these will get called before and after *Compile* respectively, but only when it applies in the matrix.

### Optimized compilation

When you are done compiling any code or other outputs from projects using the [[Invoke MSBuild cmdlet]]  these files are copied to the drop location of the build. This step only occurs during a local or commit build. In all other environments, commit is skipped and the output files from the prior environment's changeset are used by the script. 

This allows deployment of reused binaries and deployment packages from the "Commit" environment to "Test", "CapacityTest", or "Demo"; and from "Test" to "Production" without recompiling them.