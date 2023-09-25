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