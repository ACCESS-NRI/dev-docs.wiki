The process for [Boostrapping the Tractive configuration file](https://github.com/ietf-ribose/tractive#boostrapping-the-tractive-configuration-file) is documented on the IETF-Ribose Tractive documentation page.
Unfortunately that documentation is also incomplete and slightly incorrect.

In the case of the migration of the CABLE Trac to GitHub, the following steps are performed:

```
$ find /g/data/tm70/pcl851/envs/tractive -name config.example.yaml
/g/data/tm70/pcl851/envs/tractive/share/rubygems/gems/tractive-1.0.22/config.example.yaml
$ cp /g/data/tm70/pcl851/envs/tractive/share/rubygems/gems/tractive-1.0.22/config.example.yaml tractive.config.yaml
```
In `tractive.config.yaml`, replace
```
trac:
  # Trac database location
  database: sqlite://db/trac.db
  # database: mysql2://user:password@host:port/database
  # database: mysql2://root:password@mysql:3306/foobar

  # URL of the Trac "tickets" interface
  ticketbaseurl: https://example.org/trac/foobar/ticket

# GitHub-specific information
github:
  # Target GitHub organization and repo name
  repo: 'example-org/target-repository'

  # GitHub user Personal Access Token
  token: 'ghp_fpsc4de1f0c46e01576810740c9242097cba4619486'

# RevMap file to use for migration
revmap_path: ./example-revmap.txt
```
with
```
# Trac-specific information
trac:
  # Trac database location
  database: sqlite://trac/cable/db/trac.db

  # URL of the Trac "tickets" interface
  ticketbaseurl: https://trac.nci.org.au/trac/cable

# GitHub-specific information
github:
  # Target GitHub organization and repo name
  repo: 'CABLE-LSM/CABLE-Trac-archive'

  # GitHub user Personal Access Token
  token: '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'

  local_repo_path: ./cable-git
# RevMap file to use for migration
revmap_path: ./cable.revmap.txt
```

