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
1. Save a copy of `tractive.config.yaml` as `tractive.config.all.0.yaml`.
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
1. Edit `tractive.config.yaml` to change `github:` `repo:` to `penguian/cable-trac`, `token:` to the new personal access token,
and every instance of `username:` to `penguian` (the owner of the personal repository). Save a copy as `tractive.config.personal.1.yaml`.
1. Run Tractive as follows:
   ```
   tractive --verbose 2>&1 | tee logs/tractive.personal.1.log
   ``` 
   This may result in an error such as:
   ```
   [2023-10-09 13:50:19] DEBUG | ..owner in trac: srb001@csiro.au
   /g/data/tm70/pcl851/envs/tractive/share/rubygems/gems/tractive-1.0.22/lib/tractive/migrator/converter/trac_to_github.rb:184:in `compose': 
   undefined method `[]' for nil:NilClass (NoMethodError)
             github_owner = @users[owner]["username"]
                                         ^^^^^^^^^^^^
   ```
   Each time this error occurs, add the owner as a new user in `tractive.config.yaml` and run Tractive again as above, replacing `personal.1.` with `personal.n.` for each step `n`.

   Note: 
   1. The `DEBUG` message is printed because the Tractive Ruby code in the function `compose` in
`/g/data/tm70/pcl851/envs/tractive/share/rubygems/gems/tractive-1.0.22/lib/tractive/migrator/converter/trac_to_github.rb` has been changed from
      ```
          github_owner = @users[owner]["username"]
          $logger.debug("..owner in trac: #{owner}")
      ```
      to
      ```
          $logger.debug("..owner in trac: #{owner}")
          github_owner = @users[owner]["username"]
      ```
   2. [Newer versions of Tractive have better error messages](https://github.com/ietf-ribose/tractive/pull/109).
1. In this case, the users added after two runs are:
   ```
   ned@nedhaughton.com:
     email: ned@nedhaughton.com
     name: Ned Haughton
     username: penguian
   [...]
   srb001@csiro.au:
     email: srb001@csiro.au
     name: Jhan Srbinovsky
     username: penguian
   ```
1. In this case, the `tractive` command succeeds on the third run.
1. Run the following command to obtain a list of owners
   ```
   $ grep owner logs/tractive.personal.*.log | cut -d':' -f5 logs/tractive.owners.log | sort -u > owners.txt
   ```

Stage 3 involves reconciling the owners obtained in Stage 2 with the members of the GitHub organization to be used for the organizational repository. In the case of migration of CABLE Trac to Github, this organization is CABLE-LSM.
The problem in this case is that the names provided in `current_cable_users.txt` don't always correspond to the names of users known to GitHub. Luckily, only the 24 members of the CABLE-LSM organization need to be examined. This examination results in the following differences between the file `current_cable_users.clean.txt` produced in [4 Reposurgeon](https://github.com/ACCESS-NRI/dev-docs/wiki/Trac-to-Github-migration-4-Reposurgeon) Step 5 and `current_cable_users.github.txt`.
```
$ diff -yw --suppress-common-lines current_cable_users.clean.txt current_cable_users.github.txt 
ab7412 = Alison Bennett					      |	ab7412 = Alison C Bennett
amu561 = Anna Ukkola					      |	amu561 = aukkola
aph502 = Aidan P Heerdegen				      |	aph502 = Aidan Heerdegen
mm3972 = Mengyuan Mu					      |	mm3972 = Mu Mengyuan
rk4417 = Ramzi Kutteh					      |	rk4417 = rkutteh
rml599 = Rachel Law					      |	rml599 = rml599gh
yxw599 = Yingping Wang					      |	yxw599 = yingping Wang
zh1263 = Zhongmin Hu					      |	zh1263 = zhongmin2023
```
Edit `current_cable_users.github.txt` to produce `current_cable_users.github.extra.txt`, adding owners from `extra_cable_users.txt`
that correspond to members of the `CABLE-LSM` `dev` team. The differences are as follows.
```
$ diff -yw --suppress-common-lines current_cable_users.github.txt current_cable_users.github.extra.txt
                                                              > B Pak = Bernard Pak
                                                              > EAK/JS/BP = JhanSrbinovsky
                                                              > jhan = JhanSrbinovsky
                                                              > Jhan = JhanSrbinovsky
                                                              > lxs599 jxs599 = Lauren Stevens
                                                              > ned@nedhaughton.com = Ned Haughton
                                                              > srb001@csiro.au = JhanSrbinovsky 
                                                              > ying-ping wang = yingping Wang
                                                              > yp wang = yingping Wang
```
Culled backup of Bash history:
```
 1000  cd /g/data/tm70/pcl851/tractive/cable-trac-github/
 1018  conda_env_tractive
 1037  export PYTHONPATH=$PWD/../bin:$PYTHONPATH
 1045  python ../bin/update_tractive_users_as_devs.py > tractive.config.devs.raw.yaml
 1047  cp -a tractive.config.devs.raw.yaml tractive.config.devs.yaml 
 1048  gvim tractive.config.devs.yaml
 1052  gvim tractive.config.owners.yaml
 1054  cat tractive.config.users.yaml tractive.config.owners.yaml >tractive.config.users.owners.yaml
 1058  grep '^  [^ ]' tractive.config.users.owners.yaml|sort >extra_cable_users.txt
 1059  cp -a current_cable_users.github.txt current_cable_users.github.extra.txt
 1060  gvim extra_cable_users.txt current_cable_users.github.extra.txt 
 1066  cp -a cable.map cable.extra.map
 1075  sort -k 3 current_cable_users.github.extra.txt > current_cable_users.github.extra.sorted.txt
 1078  mv cable.extra.map cable.github.map
 1091  gvim cable.github.map
 1093  ../bin/format_github_map.py | sort -u > cable.github.extra.sorted.map
 1102  ../bin/create_tractive_users_as_devs.py >tractive.config.users.as-devs.yaml
 1106  cp -a tractive.config.yaml tractive.config.2023-10-09.yaml
 1108  cp -a cable.map cable.2023-09-28.map
 1112  csplit -f tractive.config. tractive.config.yaml '/^users:/' '/^milestones:/';chmod go-rwx tractive.config.00
 1118  cat tractive.config.00 tractive.config.users.as-devs.yaml tractive.config.02 >tractive.config.yaml;chmod go-rwx tractive.config.yaml
 1121  mv cable.github.extra.sorted.map cable.github.map
```

Manually edit `cable.map` to produce `cable.github.map`, to use the GitHub names corresponding to members of the `CABLE-LSM` dev team. Differences are as follows. 
```
$ diff -yw --suppress-common-lines cable.map cable.github.map 
ab7412 = Alison Bennett <ab7412@nci.org.au>                   | ab7412 = Alison C Bennett <ab7412@nci.org.au>
amu561 = Anna Ukkola <amu561@nci.org.au>                      | amu561 = aukkola <amu561@nci.org.au>
                                                              > aph502 = Aidan Heerdegen <aph502@nci.org.au>
mm3972 = Mengyuan Mu <mm3972@nci.org.au>                      | mm3972 = Mu Mengyuan <mm3972@nci.org.au>
rk4417 = Ramzi Kutteh <rk4417@nci.org.au>                     | rk4417 = rkutteh <rk4417@nci.org.au>
rml599 = Rachel Law <rml599@nci.org.au>                       | rml599 = rml599gh <rml599@nci.org.au>
yxw599 = Yingping Wang <yxw599@nci.org.au>                    | yxw599 = yingping Wang <yxw599@nci.org.au>
                                                              > zh1263 = zhongmin2023 <zh1263@nci.org.au>
```



