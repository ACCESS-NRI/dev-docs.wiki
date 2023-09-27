This page describes the use of [Reposurgeon](http://www.catb.org/~esr/reposurgeon/repository-editing.html) to migrate a Subversion repository to Git. In the case of migration of CABLE Trac to Github, the Subversion repository is https://trac.nci.org.au/svn/cable/

The brief summary given on the [IETF-Ribose Tractive page](https://github.com/ietf-ribose/tractive#migrate-svn) is incomplete and incorrect in parts. 
1. Step 1. should say `repotool initialize {name-of-repo} {source-vcs-type} {destination-vcs-type}`. 
   In the case of migration of CABLE Trac to Github:
```
$ repotool initialize cable svn git
```
2. In Step 2. the `--branchify` option [was retired after Reposurgeon 4.30](http://www.catb.org/esr/reposurgeon/repository-editing.html), so `READ_OPTIONS` should remain blank. 
   In the case of migration of CABLE Trac to Github, `REMOTE_URL` is set to:
   ```
   REMOTE_URL = https://trac.nci.org.au/svn/cable
   ```
3. Step 3. is OK.
4. Step 4. (downloading the Subversion repository in mirror mode) is quite complicated and needs a more detailed description.
   In the case of migration of CABLE Trac to Github, the URL `svn://trac.nci.org.au/svn/cable/` does not work from Gadi login. It fails with (e.g.):

   ```
   $ svn list svn://trac.nci.org.au/svn/cable
   svn: E170013: Unable to connect to a repository at URL 'svn://trac.nci.org.au/svn/cable'
   svn: E000113: Can't connect to host 'trac.nci.org.au': No route to host
   ```
   Also, to prevent Subversion from storing plaintext passwords, the file `~/.subversion/servers` must contain (e.g.)
   ```
   [groups]
   ncitrac = trac.nci.org.au

   [global]

   [ncitrac]
   username = pcl851
   store-plaintext-passwords = no
   ```
   Once this is done, the URL https://trac.nci.org.au/svn/cable works.
   ```
   $ svn list https://trac.nci.org.au/svn/cable
   Authentication realm: <https://trac.nci.org.au:443> NCI Projects
   Password for 'pcl851': ******************

   branches/
   tags/
   trunk/
   ```
   The steps to create the mirror of the Subversion CABLE repository are then:
   ```
   $ svnrdump dump https://trac.nci.org.au/svn/cable >cable.dump
   $ svnadmin create cable-mirror
   $ cp -a cable-mirror/hooks/pre-revprop-change.tmpl cable-mirror/hooks/pre-revprop-change
   $ svnadmin load cable-mirror < cable.dump 2>&1 | tee cable-mirror.load.log
   ```