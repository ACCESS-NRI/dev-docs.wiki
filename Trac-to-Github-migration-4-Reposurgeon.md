This page describes the use of [Reposurgeon](http://www.catb.org/~esr/reposurgeon/repository-editing.html) to migrate a Subversion repository to Git. In this case, the Subversion repository is https://trac.nci.org.au/svn/cable/

The brief summary given on the [IETF-Ribose Tractive page](https://github.com/ietf-ribose/tractive#migrate-svn) is incomplete and incorrect in parts. 
1. Step 1. should say `repotool initialize {name-of-repo} {source-vcs-type} {destination-vcs-type}`. In this case:
```
$ repotool initialize cable svn git
```
2. In Step 2. the `--branchify` option [was retired after Reposurgeon 4.30](http://www.catb.org/esr/reposurgeon/repository-editing.html), so `READ_OPTIONS` should remain blank.
3. Step 3. is OK.
4. Step 4. (downloading the Subversion repository in mirror mode) is quite complicated and needs a more detailed description.

