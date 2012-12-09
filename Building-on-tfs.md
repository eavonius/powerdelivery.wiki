For each powerdelivery pipeline you create with the [[Add Pipeline utility|adding powerdelivery to a tfs project]] there are 4 builds created on TFS.

### Queue a Commit build
1. Right click the build in TFS explorer (or use the TFS portal web site) and select "Queue build". 
2. Click OK to queue the build.

### Queue a Test or Capacity Test build
1. Right click the build in TFS explorer and select "Queue build". 
2. Select the "Parameters" tab from the dialog that appears.
3. Enter the build number of a successful Commit build in the "Prior Build" parameter field. You can find this in the log of the Commit build you want to promote to your test or capacity test environment.
4. Click OK to queue the build.

### Production
1. Right click the build in TFS explorer and select "Queue build". 
2. Select the "Parameters" tab from the dialog that appears.
3. Enter the build number of a successful Test build that was marked as accepted in the "Prior Build" parameter field. You can find this in the log of the Test build you want to promote to your production environment.
4. Click OK to queue the build.