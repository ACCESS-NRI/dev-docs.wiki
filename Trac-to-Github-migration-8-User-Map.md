[The IETF-Ribose Tractive documentation](https://github.com/ietf-ribose/tractive) [describes the Trac to Github user mapping within the Tractive configuration file](https://github.com/ietf-ribose/tractive#user-mapping) `tractive.config.yaml` but does not provide any method to automate this mapping beyond the [creation of the bootstrap configuration information](https://github.com/ietf-ribose/tractive#bootstrapping-the-configuration-file-with-information).

In the case of migration of CABLE Trac to Github, in the working directory `/g/data/tm70/pcl851/tractive/cable-trac-github`, run the following commands:
```
$ sed -i '1d' tractive.config.bootstrap.yaml
$ conda_env_tractive
$ export PYTHONPATH=$PWD/../bin:$PYTHONPATH
$ ../bin/bootstrap_tractive_users.py cable.test.map tractive.config.bootstrap.yaml >tractive.config.users.raw.yaml
```
where `bootstrap_tractive_users.py` uses the two files `cable.map` and `tractive.config.bootstrap.yaml` to create a YAML file with GitHub usernames corresponding to most of the NCI usernames found in these two files. 

The output file `tractive.config.users.raw.yaml` is then postprocessed:
```
$ sed "s/? ''/'':/;s/: email:/  email:/" tractive.config.users.raw.yaml >tractive.config.users.yaml
```


