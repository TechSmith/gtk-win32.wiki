## TechSmith GTK Build Info
This repo is a fork of https://github.com/wingtk/gvsbuild. 

We've slightly modified the README to point at this wiki and added two files to help build and manage the set of GTK libraries:
* pango-tsc-package.autopkg
* tsc-azure-pipeline.yml


## How to update GTK/Pango libraries

1. Clone this repository locally
```
git clone https://github.com/TechSmith/gtk-win32.git
```

2. Set the original repo as your upstream repo
```
git remote add upstream https://github.com/wingtk/gvsbuild.git
```

3. Update your local Master to be in sync with the original repo

Since we have altered the repo, you need to rebase it.
```
git rebase upstream/master
```
and resolve the conflict if any.

4. Update the forked repo master by pushing the local repo up

Because you have rebased it, then you’ll need to force push it back to master
```
git push -f origin master
```

  
