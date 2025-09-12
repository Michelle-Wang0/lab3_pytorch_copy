## Summary
This is a copy of https://github.com/pytorch/pytorch

The repository was used to demonstrate basic git and github concepts to students taking the course Machine Learning in Production at CMU. Please see the course website for instructions on this lab 3.

## Bug Tracker
1. When cloning the repo on windows, I got file names too long error so the checkout failed. Some files were added but others were not. FIX: delete the cloned repo and run the following command to increase git allowed length. `git config --global core.longpaths true`. The problem is related to Windows not allowing filenames over 260 characters long. You can also edit your Windows registry to fix this.

2. Merge conflict was resolved with `merge-conflict` branch and this is the additional code change.