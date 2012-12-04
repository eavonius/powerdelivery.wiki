You can easily enable a TFS project to use powerdelivery using the included New Project utility.

This file is [[NewProject.ps1|https://github.com/eavonius/powerdelivery/blob/master/NewProject.ps1]] located in the root directory you extracted powerdelivery to.

The syntax of this utility is:

``````````````````````````````````````````````````
.\NewProject.ps1 -name "My Project" -templateName "WebSite" -tfsCollectionUri "http://your-tfsserver/tfs" -tfsProjectName "My Project"
``````````````````````````````````````````````````