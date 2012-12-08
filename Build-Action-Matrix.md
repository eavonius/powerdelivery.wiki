Depending on the environment the build is targeting, a sequence of functions in your build script are called that 
you will write PowerShell statements in to do the automation. The matrix below shows the order of execution of these functions from top to bottom and which are called in each environment.

<table>
  <tr>
    <th>Function</th><th>[[Local|Local Environment Builds]]</th><th>[[Commit|Commit Environment Builds]]</th><th>[[Test|Test Environment Builds]]</th><th>[[Capacity Test|Capacity Test Environment Builds]]</th><th>[[Production|Production Environment Builds]]</th>
  </tr>
  <tr>
    <td>[[Initialize|Initialize function]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>  
  </tr>
  <tr>
    <td>[[Compile|Compile function]]</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td>  
  </tr>
  <tr>
    <td>[[TestUnits|TestUnits function]]</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>[[SetupEnvironment|SetupEnvironment function]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>[[Deploy|Deploy function]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>[[TestEnvironment|TestEnvironment function]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>[[TestAcceptance|TestAcceptance function]]</td><td>No</td><td>Yes</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>[[TestCapacity|TestCapacity function]]</td><td>No</td><td>No</td><td>No</td><td>Yes</td><td>No</td>
  </tr>
</table>

All functions are optional and you may choose which to include in your build script depending on what features you'd like your delivery pipeline to support.

### Pre/Post functions

In addition to the above functions, you may also add a function with the same name starting with "Pre" and "Post" as needed if you need something to happen before or after a step, but only when it occurs. For example you can add a **PreCompile** and/or **PostCompile** function to your script and these will get called before and after *Compile* respectively, but only when it applies in the matrix.

### Optimized compilation

If you use the [[Invoke MSBuild cmdlet]] inside your build script's Commit function, any output from built MSBuild projects is copied to the drop location of the TFS build. This step only occurs during a build that targets the "Local" or "Commit" environment. In builds that target all other environments, the Commit function is not called and powerdelivery copies files from the prior environment's changeset to the drop location for that build. 

You will want to use the Deploy method to publish to a web site for example, or to take a compiled set of database changes from another tool and actually apply them to the target environment. In a "Test" build you'll actually be deploying binaries that were compiled in a prior "Commit" build of the same changeset. Furthermore in "Production", you'll be deploying the same assets you already used in "Test" without recompiling them.

"Demo" and "CapacityTest" builds use the assets from a prior "Commit" build as well. They just cannot be promoted to "Production" later.