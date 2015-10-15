### Getting the source

Create a new directory to hold whatever branches you are going to work on:
```powershell
mkdir D:\Projects\powerdelivery
```

Checkout the master to a subdirectory:
```powershell
cd D:\Projects\powerdelivery
git clone https://github.com/eavonius/powerdelivery.git --branch master --single-branch master
```

If you want to work with the website, check it out as well to a parallel directory:
```powershell
cd D:\Projects\powerdelivery
git clone https://github.com/eavonius/powerdelivery.git --branch gh-pages --single-branch gh-pages
```

This will give you a *gh-pages* subdirectory where you can work with the site, and a *master* subdirectory where you can work on powerdelivery's source itself.

### Running a development version of powerdelivery

##### To test builds locally using your local copy:

1. Edit the system environment variable named **PSMODULEPATH** and check to see if you already have a copy of powerdelivery in that path. It would be listed as a subdirectory of the Chocolatey directory (assuming you installed it from there). 

1. If the path to powerdelivery exists pointing to Chocolatey, you will want to *remove* that path from the PSMODULE path environment variable.

1. Add the path to your **master** directory containing the source (D:\Projects\powerdelivery\master in the example above) to the PSMODULEPATH environment variable.

1. If you have any open PowerShell Windows, you need to execute the following to reload it from the new location:
    ```powershell
Import-Module powerdelivery -Force
```
    You should also do this anytime you make a change to the source and want to test it.

##### To test builds on TFS using your local copy:

Follow the same instructions as above, but you will need to **restart the Visual Studio TFS Build Agent service** on your build agent computer after the last step. This will cause the build agent to pick up the new PSMODULEPATH entry pointing to the local source version of powerdelivery.

You should also restart this service anytime you make a change to the source and want to test it.

### To work with the github pages site

1. Checkout the gh-pages branch
1. Install [Jekkyl on Windows](http://jekyll-windows.juthilo.com/) including Pygments with Python.
1. Run .\server.ps1 from the root of the branch in PowerShell.