This page and its daughter pages document the process for migration of Trac to Github, focusing on the migration of CABLE Trac tickets to Github issues, using [IETF-Ribose Tractive](https://github.com/ietf-ribose/tractive).

The full process is only partially documented at https://github.com/ietf-ribose/tractive with some necessary details missing. In summary, the full process is:
1. [Obtain all necessary permissions](Trac-to-Github-migration-1-Permissions).
1. [Set up communications between the migration host, the Trac server host, and Github](Trac-to-Github-migration-2-Communications).
1. For a repository in a Github organization:
   1. Determine the Trac username, real name, email address, and Github username of each Trac user.
   1. Create the Github repository
   1. Grant Github repository permissions to the correct organization members.
1. Set up a Conda environment and install all the required software.
1. Use [Reposurgeon](http://www.catb.org/~esr/reposurgeon/repository-editing.html) to migrate the Subversion repository to Github.
1. Build the SVN Revision to Git Commit RevMap.
1. Bootstrap the Tractive config file.
1. Configure the mapping in the Tractive config file.
1. Run Tractive.
