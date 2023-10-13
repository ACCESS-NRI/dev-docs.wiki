Setting up communications between the migration host, the Trac server host, and Github involves setting up SSH keys and configurations. In the case of migrating CABLE Trac from trac.nci.org.au to Github, the migration host is Gadi login and the Trac server host is trac.nci.org.au.
The reasons why `trac.nci.org.au` itself could not be used as the migration host are 
1. The software on `trac.nci.org.au` is quite old, making it harder to set up current Conda and Ruby software.
2. The `trac.nci.org.au` host itself is due to be retired, probably by the end of 2023.
3. At the time that I set up the migration software at `/g/data/tm70`, the user `pcl851` did not have needed permissions to install software on `trac.nci.org.au`.

The complication involved in setting up communication between Gadi and `trac.nci.org.au` is that `trac.nci.org.au` is accessible only from `accessdev.nci.org.au`, making it necessary to configure an SSH `ProxyJump`.

The documentation for setting up SSH communication to Github is at https://docs.github.com/en/authentication/connecting-to-github-with-ssh

The user `pcl851` has the following files set up on each of Gadi, Accessdev, and trac.nci.org.au:

### Gadi
`~/.ssh/authorized_keys`: Authorized keys including:
```
ssh-rsa A... pcl851@accessdev.nci.org.au
ssh-rsa A... pcl851@tracv7.nci.org.au
```
`~/.ssh/config`: SSH config containing:
```
Host accessdev
    HostName accessdev
    IdentityFile ~/.ssh/id_rsa_trac
    IdentitiesOnly yes
#
Host trac
    HostName trac
    IdentityFile ~/.ssh/id_rsa_trac
    IdentitiesOnly yes
    ProxyJump accessdev
```
`~/.ssh/id_ed25519*`: Private and public SSH keys for Github.

`~/.ssh/id_rsa_trac*`: Private and public SSH keys for Trac.

`~/.ssh/known_hosts`: Known hosts including:
```
accessdev,130.56.244.72 ssh-rsa A...
trac ecdsa-sha2-nistp256 A...
github.com ssh-ed25519 A...
```
### Accessdev
`~/.ssh/authorized_keys`: Authorized keys including:

```
ssh-rsa A... pcl851@gadi-login-02.gadi.nci.org.au
ssh-rsa A... pcl851@gadi-login-04.gadi.nci.org.au
ssh-rsa A... pcl851@tracv7.nci.org.au
```
`~/.ssh/id_rsa_trac*`: Private and public SSH keys for Trac.

`~/.ssh/known_hosts`: Known hosts including:
```
trac,192.43.239.236 ssh-rsa A...
gadi,203.0.19.85 ssh-rsa A...
gadi.nci.org.au ssh-rsa A...
```

### trac.nci.org.au
`~/.ssh/authorized_keys`: Authorized keys including:
```
ssh-rsa A... pcl851@accessdev.nci.org.au
ssh-rsa A... pcl851@gadi-login-02.gadi.nci.org.au
ssh-rsa A... pcl851@accessdev.nci.org.au
ssh-rsa A... pcl851@gadi-login-04.gadi.nci.org.au
```
`~/.ssh/id_rsa_trac*`: Private and public SSH keys for Trac.

`~/.ssh/known_hosts`: Known hosts including:
```
accessdev,130.56.244.72 ssh-rsa A...
gadi,203.0.19.85 ecdsa-sha2-nistp256 A...
```
