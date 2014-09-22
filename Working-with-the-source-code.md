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