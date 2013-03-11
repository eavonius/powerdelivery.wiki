Depending on the environment the build is targeting, a sequence of code blocks in your build script are called that you will write PowerShell statements in to do the automation. The matrix below shows the order of execution of these blocks from top to bottom and which are called in each environment.

<table>
  <tr>
    <th>Block</th><th>[[Local|Local Environment Builds]]</th><th>[[Commit|Commit Environment Builds]]</th><th>[[Test|Test Environment Builds]]</th><th>[[Capacity Test|Capacity Test Environment Builds]]</th><th>[[Production|Production Environment Builds]]</th>
  </tr>
  <tr>
    <td>[[Init|Initialize block]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>  
  </tr>
  <tr>
    <td>[[Compile|Compile block]]</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td>  
  </tr>
  <tr>
    <td>[[TestUnits|TestUnits block]]</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>[[SetupEnvironment|SetupEnvironment block]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>[[Deploy|Deploy function]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>[[TestEnvironment|TestEnvironment block]]</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td><td>Yes</td>
  </tr>
  <tr>
    <td>[[TestAcceptance|TestAcceptance block]]</td><td>No</td><td>Yes</td><td>No</td><td>No</td><td>No</td>
  </tr>
  <tr>
    <td>[[TestCapacity|TestCapacity block]]</td><td>No</td><td>No</td><td>No</td><td>Yes</td><td>No</td>
  </tr>
</table>

All functions are optional and you may choose which to include in your build script depending on what features you'd like your delivery pipeline to support.

### Optimized compilation

Any files you copy to the drop location of your build will be available in builds other than [[Local|Local environment builds]] and [[Commit|Commit environment builds]]. This means you need to do any compilation in the Compile block which will not get re-ran in [[Test|Test environment builds]] or [[Production|Production environment builds]] builds.

You will want to use the [[Deploy|Deploy block]] block to publish to a web site for example, or to take a compiled set of database changes from another tool and actually apply them to the target environment. In a Test build you'll actually be deploying binaries that were compiled in a prior Commit build of the same changeset. Furthermore in [[Production|Production environment builds]], you'll be deploying the same assets you already used in Test without recompiling them.

[[Capacity Test|Capacity test environment builds]] builds use the assets from a prior Commit build as well. They just cannot be promoted to Production later.