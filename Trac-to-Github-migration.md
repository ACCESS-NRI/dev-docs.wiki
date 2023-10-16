This page and its daughter pages document the process for migration of Trac to Github, focusing on the migration of CABLE Trac tickets to Github issues, using [IETF-Ribose Tractive](https://github.com/ietf-ribose/tractive).

The full process is only partially documented at https://github.com/ietf-ribose/tractive with some necessary details missing. In summary, the full process is:
1. [Obtain all necessary permissions](Trac-to-Github-migration#1-permissions).
1. [Set up communications between the migration host, the Trac server host, and Github](Trac-to-Github-migration-2-Communications).
1. [Set up a Conda environment and install all the required software](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-3-Software).
1. [Use Reposurgeon to migrate the Subversion repository to Git](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-4-Reposurgeon).
1. [Build the SVN Revision to Git Commit RevMap](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-5-RevMap).
1. [Create the Github repository and grant permissions to relevant users](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-6-Repository).
1. [Bootstrap the Tractive config file](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-7-Bootstrapping).
1. [Create a Trac to Github user map](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-8-User-Map).
1. [Configure the Tractive config file](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-9-Configure-the-Tractive-config-file).
1. [Run Tractive](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-10-Run-Tractive).

## 1. Permissions

For the migration of CABLE Trac from https://trac.nci.org.au/trac/cable to https://github.com/CABLE-LSM/CABLE-Trac-archive the following permissions are needed, at the minimum:
1. Permission to migrate from CABLE Subversion and CABLE Trac.

   Ensure that you can use an NCI userid with 
   1. SSH login permission to trac.nci.org.au
   1. File system permissions on trac.nci.org.au to Apache, Subversion and Trac directories such as
      ```
      /data/backups/svn
      /data/httpd/default/html/svn
      /data/svn
      /usr/lib64/python2.7/site-packages/svn
      /usr/lib/python2.7/site-packages/tracopt/versioncontrol/svn
      /var/www.old/html/svn
      ```
      ```
      /data/backups/trac
      /data/httpd/trac
      /data/httpd/usage/trac
      /data/trac
      /etc/trac
      /usr/lib/python2.7/site-packages/trac
      /usr/share/trac
      ```
1. Permission to create and populate CABLE-LSM repositories such as https://github.com/CABLE-LSM/CABLE-Trac-archive.
 
   Ensure that you can use a Github userid that is a member of both of the https://github.com/orgs/CABLE-LSM teams [Admins](https://github.com/orgs/CABLE-LSM/teams/Admins) and [devs](https://github.com/orgs/CABLE-LSM/teams/devs). 

