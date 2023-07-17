# Mirror

A Spack mirror contains the source code for Spack packages. On Gadi, a compute node does not allow Spack to download the source code from the Internet. A Spack mirror allows building Spack packages on a Gadi compute node.

## How to create a Spack mirror

$ spack spec <package-name> > ./mirror.list

$ spack mirror create --file ./mirror.list

## How to add a Spack mirror to a Spack repository

$ spack mirror add local_filesystem file://<FULLPATH_TO_MIRROR_DIR>