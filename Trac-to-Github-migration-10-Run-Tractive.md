The final step in Trac to GitHub migration is to run Tractive. The [IETF-Ribose Tractive README file](https://github.com/ietf-ribose/tractive#running-tractive) gives a detailed description of how to run Tractive.

In the case of the CABLE Trac to Github migration, assuming that all of the previous steps have succeeded, run the following commands in the
`/g/data/tm70/pcl851/tractive/cable-trac-github` directory on Gadi login.
```
$ conda_env_tractive
$ tractive --verbose 2>&1 | tee logs/tractive.organization.0.log
```
If the `tractive` command fails, the log should help to diagnose the problem.
Examples:

1.
   ```
   ERROR | 404 Not Found
   ```
   This sometimes occurs when the Personal Access Token does not include some necessary scope.
