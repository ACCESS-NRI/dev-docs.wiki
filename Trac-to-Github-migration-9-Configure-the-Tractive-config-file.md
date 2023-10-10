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
The problem in this case is that the names provided in `current_cable_users.txt` don't always correspond to the names of users known to GitHub. Luckily, only the 24 members of the CABLE-LSM organization need to be examined. This examination results in the following differences.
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
Temporary backup of Bash history:
```
 1000  cd /g/data/tm70/pcl851/tractive/cable-trac-github/
 1001  ls ../bin
 1002  cat ../bin/get_github_names.py
 1003  cd ../bin
 1004  ls
 1005  cat github_token.py 
 1006  grep token: ../cable-trac-github/*.yaml
 1007  mv github_token.py github_organization_token.py 
 1008  cp -a github_organization_token.py github_personal_token.py
 1009  gvim github_personal_token.py
 1010  ls -lh
 1011  cat format_author_map.py 
 1012  chmod go+r format_author_map.py 
 1013  grep token *.py
 1014  gvim bootstrap_tractive_users.py 
 1015  ls -a
 1016  rm .*.swp
 1017  gvim bootstrap_tractive_users.py 
 1018  conda_env_tractive
 1019  ./get_cable_lsm_members.py
 1020  chmod +x ./get_cable_lsm_members.py
 1021  ./get_cable_lsm_members.py
 1022  chmod +x ./get_cable_lsm_devs.py
 1023  ./get_cable_lsm_devs.py
 1024  ls -lht ../cable-trac-github/*.yaml
 1025  cd ..
 1026  ls -a
 1027  cd cable-trac-github/
 1028  ls -a
 1029  history > .history/history.$(date --iso).0.txt
 1030  ls .history
 1031  cd ../bin
 1032  ls -lht
 1033  rm update_tractive_users_as_team_members.py
 1034  chmod +x ./update_tractive_users_as_devs.py 
 1035  ./update_tractive_users_as_devs.py | more
 1036  cd ../cable-trac-github/
 1037  export PYTHONPATH=$PWD/../bin:$PYTHONPATH
 1038  ../bin/update_tractive_users_as_devs.py
 1039  python get_cable_lsm_devs.py | more
 1040  python ../bin/get_cable_lsm_devs.py | more
 1041  python ../bin/get_cable_lsm_devs.py | grep email
 1042  python ../bin/get_cable_lsm_devs.py | more
 1043  python ../bin/update_tractive_users_as_devs.py 
 1044  ls *.yaml
 1045  python ../bin/update_tractive_users_as_devs.py > tractive.config.devs.raw.yaml
 1046  ls -lht
 1047  cp -a tractive.config.devs.raw.yaml tractive.config.devs.yaml 
 1048  gvim tractive.config.devs.yaml
 1049  grep JhanS *.yaml
 1050  diff -ub tractive.config.users.yaml tractive.config.all.0.yaml |more
 1051  ls tractive.config.owners.yaml
 1052  gvim tractive.config.owners.yaml
 1053  cat tractive.config.users.yaml tractive.config.owners.yaml tractive.config.users.owners.yaml
 1054  cat tractive.config.users.yaml tractive.config.owners.yaml >tractive.config.users.owners.yaml
 1055  grep '^  [^ ]' tractive.config.users.owners.yaml
 1056  grep '^  [^ ]' tractive.config.users.owners.yaml|sort
 1057  ls *.txt
 1058  grep '^  [^ ]' tractive.config.users.owners.yaml|sort >extra_cable_users.txt
 1059  cp -a current_cable_users.github.txt current_cable_users.github.extra.txt
 1060  gvim extra_cable_users.txt current_cable_users.github.extra.txt 
 1061  diff -yw --suppress-common-lines current_cable_users.clean.txt current_cable_users.github.extra.txt 
 1062  ls ../bin
 1063  gvim ../bin/*.py
 1064  ls *.map
 1065  ls -lht *.map
 1066  cp -a cable.map cable.extra.map
 1067  more cable.map
 1068  more current_cable_users.github.extra.txt 
 1069  man sort
 1070  man soert
 1071  man sort
 1072  sort -k 3- current_cable_users.github.extra.txt 
 1073  sort -k 3 current_cable_users.github.extra.txt 
 1074  man sort
 1075  sort -k 3 current_cable_users.github.extra.txt > current_cable_users.github.extra.sorted.txt
 1076  ls *map*
 1077  ls -lht *.map
 1078  mv cable.extra.map cable.github.map
 1079  gvim cable.github.map
 1080  sort -k 3 cable.github.map > cable.github.sorted.map
 1081  ls -lht *map
 1082  diff -ub cable.map cable.github.sorted.map
 1083  wc -l *map
 1084  diff -ub cable.map cable.github.map
 1085  diff -yw --suppress-common-lines cable.map cable.github.map
 1086  sort -k 3 -u cable.github.map > cable.github.sorted.map
 1087  wc -l *map
 1088  ls -lht *.txt
 1089  chmod +x ../bin/format_github_map.py 
 1090  ../bin/format_github_map.py 
 1091  gvim cable.github.map
 1092  ../bin/format_github_map.py 
 1093  ../bin/format_github_map.py | sort -u > cable.github.extra.sorted.map
 1094  more cable.github.extra.sorted.map
 1095  ls -lht *.map
 1096  wc -l *.map
 1097  cat cable.github.extra.sorted.map 
 1098  ls -lh ../bin/*.py
 1099  chmod +x ../bin/create_tractive_users_as_devs.py
 1100  ../bin/create_tractive_users_as_devs.py
 1101  ls *.yaml
 1102  ../bin/create_tractive_users_as_devs.py >tractive.config.users.as-devs.yaml
 1103  ls -lht *.yaml
 1104  more tractive.config.users.as-devs.yaml 
 1105  ls -lht *.yaml
 1106  cp -a tractive.config.yaml tractive.config.2023-10-09.yaml
 1107  ls -lht *.map
 1108  cp -a cable.map cable.2023-09-28.map
 1109  grep orig.00 .history/*
 1110  grep orig.00 ../cable/.history/*
 1111  grep csplit .history/*
 1112  csplit -f tractive.config. tractive.config.yaml '/^users:/' '/^milestones:/';chmod go-rwx tractive.config.00
 1113  grep token tractive.config*
 1114  man grep
 1115  grep -l token tractive.config*
 1116  grep -l token tractive.config* | xargs ls -lh
 1117  ls tractive.config*yaml
 1118  cat tractive.config.00 tractive.config.users.as-devs.yaml tractive.config.02 >tractive.config.yaml;chmod go-rwx tractive.config.yaml
 1119  ls *.map
 1120  ls -lht *.map
 1121  mv cable.github.extra.sorted.map cable.github.map
```
 



