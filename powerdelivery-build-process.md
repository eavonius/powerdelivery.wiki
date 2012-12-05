1. If on TFS, the TFS server calls your build script passing [[parameters needed|build script parameters]]

2. The build loads the [[environment configuration|environment configuration]] for the environment this run of the build is targeting.

3. The build calls methods in the order described in the [[build action matrix]].

4. If the build succeeded without error, a row is written to the releases database to keep track of what the current build is in each environment.