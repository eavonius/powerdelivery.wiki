1. If on TFS, the TFS server calls your build script passing [[parameters needed|build script parameters]]

2. The build loads the [[environment configuration|environment configuration]] for the environment this run of the build is targeting.

3. The build calls methods in the order described in the [[action matrix|build action matrix]].

3. If the build succeeded without error, a row is written to the [[PipelineDatabase]] to keep track of what the current TFS build changeset is deployed to that environment. The included SQL Reporting Services report can be used to view which changesets are currently in each environment and can be easily added to the homepage 
of your TFS project portal.