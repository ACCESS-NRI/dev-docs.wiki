The Tractive config file is configured in stages.

In Stage 1, the previously created files are split and combined as follows:
```
$ csplit -f tractive.config.orig. tractive.config.orig.yaml '/^users:/';chmod go-rwx tractive.config.orig.*
$ csplit -f tractive.config.bootstrap. tractive.config.bootstrap.yaml '/^milestones:/'
$ rm tractive.config.orig.01 tractive.config.bootstrap.00
$ cat tractive.config.orig.00 tractive.config.users.yaml tractive.config.bootstrap.01 > tractive.config.yaml;chmod go-rwx tractive.config.yaml 
```

Stage 2 exists because the user map in the config file is incomplete. It does not necessarily include all of the Trac ticket owners as users.
To find all of these owners, create a personal GitHub repository and run `tractive` to migrate the Trac tickets to GitHub issues.

In the case of migration of CABLE Trac to Github, Stage 2 includes the following steps.
1. Save a copy of `tractive.config.yaml` as `tractive.config.personal.0.yaml`.
1. Add the following lines to `tractive.config.yaml`:
   ```
   ticket:
       delete_mocked: true
   ```
   This is to avoid [the following error](https://github.com/ietf-ribose/tractive/issues/107):
   ```
   /g/data/tm70/pcl851/envs/trac/share/rubygems/gems/tractive-1.0.22/lib/tractive/migrator/engine.rb:66:in `initialize': undefined method `[]' for nil:NilClass (NoMethodError)
         @delete_mocked_tickets = args[:cfg]["ticket"]["delete_mocked"]
   ```
   Note: [Newer versions of Tractive have better error messages](https://github.com/ietf-ribose/tractive/pull/109).
1. Create the personal https://github.com/penguian/cable-trac repository.
1. Create a [GitHub user Personal Access Token](https://github.com/settings/tokens) with  `repo` and `user` scopes to allow `tractive` to add issues to the personal repository. 
1. Edit `tractive.config.yaml` to change `github:` `repo:` to `penguian/cable-trac` and `token:` to the new personal access token. Save a copy as `tractive.config.personal.1.yaml`.
1. Run Tractive as follows:
   ```
   tractive 2>&1 | tee logs/tractive.personal.1.log
   ``` 
