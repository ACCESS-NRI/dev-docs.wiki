The Tractive config file is configured in stages.

In Stage 1, the previously created files are split and combined as follows:
```
$ csplit -f tractive.config.orig. tractive.config.orig.yaml '/^users:/';chmod go-rwx tractive.config.orig.*
$ csplit -f tractive.config.bootstrap. tractive.config.bootstrap.yaml '/^milestones:/'
$ rm tractive.config.orig.01 tractive.config.bootstrap.00
$ cat tractive.config.orig.00 tractive.config.users.yaml tractive.config.bootstrap.01 > tractive.config.yaml;chmod go-rwx tractive.config.yaml 
```

