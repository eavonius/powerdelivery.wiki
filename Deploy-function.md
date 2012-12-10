The Deploy function runs in all environments and should take the assets in your build (compiled .dll or .exe files, SSIS packages, etc.) and install them on the target server(s).

For example, you might deploy a web application using MS deploy:

``````````````````````````````
function Deploy() {
    Exec {
        msdeploy MyWebSite.deploy.cmd /p:Configuration="$environment" /m:"$siteServerName"
    }
}
``````````````````````````````