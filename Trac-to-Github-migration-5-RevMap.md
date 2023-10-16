The next step in the Trac to GitHub migration process, [as documented by the Tractive page](https://github.com/ietf-ribose/tractive#building-the-trac-revision-to-git-commit-revmap) is generating the RevMap.

In the case of migration of CABLE Trac to Github, the following commands are used.
```
$ conaa_env_tractive
$ tractive generate revmap --svn-url https://trac.nci.org.au/svn/cable --git-local-repo-path $(pwd)/cable-git --rev-timestamp-file cable.fo --revmap-output-file cable.revmap.txt
...
Progress: [==================================================] 100.00% |[2023-09-29 02:04:51] INFO  | 

Following revisions are skipped because they don't have a corresponding git commit. []
$
```
Note that the same `tractive` command, using `--svn-local-path` instead of `--svn-url` fails.
```
$ tractive generate revmap --svn-local-path $(pwd)/cable-mirror --git-local-repo-path $(pwd)/cable-git --rev-timestamp-file cable.fo --revmap-output-file cable.revmap.txt
Progress: [====                                              ] 9.49% |
svn: E155007: '/g/data/tm70/pcl851/tractive/cable-trac-github/cable-mirror' is not a working copy
/g/data/tm70/pcl851/envs/tractive/share/rubygems/gems/tractive-1.0.22/lib/tractive/revmap_generator.rb:94:in `load': invalid format, document not terminated at line 3, column 3 [parse.c:561] (Ox::ParseError)
...
```
