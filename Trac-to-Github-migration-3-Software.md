The main software components used in the migration are [Reposurgeon](http://www.catb.org/~esr/reposurgeon/) and [IETF-Ribose Tractive](https://github.com/ietf-ribose/tractive). [PyGithub](https://pygithub.readthedocs.io/en/stable/introduction.html) is also used, mainly to look up Github usernames.

The easiest way to track and maintain the software needed for the migration of Trac to Github is to create a Conda environment.
This is despite the fact that Reposurgeon is written in Go, and IETF-Ribose Tractive is written in Ruby.

A script to create a Conda and Ruby environment for the migration is included as [Trac-to-Github-migration/bin/install-tractive.sh](https://github.com/ACCESS-NRI/dev-docs/blob/16-add-trac-to-github-migration/Trac-to-Github-migration/bin/install-tractive.sh) in this repository.

A typical Conda environment for Reposurgeon and IETF-Ribose Tractive would be similar to the following list, including `pygithub`, `reposurgeon` and `ruby`:
```
/data/tm70/pcl851/envs/tractive:
#
# Name                    Version                   Build  Channel
_libgcc_mutex             0.1                        main  
_openmp_mutex             5.1                       1_gnu  
_sysroot_linux-64_curr_repodata_hack 3                   haa98f57_10  
binutils_impl_linux-64    2.38                 h2a08ee3_1  
binutils_linux-64         2.38.0               hc2dff05_0  
boltons                   23.0.0          py311h06a4308_0  
brotlipy                  0.7.0           py311h5eee18b_1002  
bzip2                     1.0.8                h7b6447c_0  
c-ares                    1.19.1               h5eee18b_0  
ca-certificates           2023.08.22           h06a4308_0  
certifi                   2023.7.22       py311h06a4308_0  
cffi                      1.15.1          py311h5eee18b_3  
charset-normalizer        2.0.4              pyhd3eb1b0_0  
conda                     23.9.0          py311h06a4308_0  
conda-package-handling    2.2.0           py311h06a4308_0  
conda-package-streaming   0.9.0           py311h06a4308_0  
cryptography              41.0.3          py311hdda0065_0  
curl                      8.4.0                hdbd6064_0  
deprecated                1.2.14             pyh1a96a4e_0    conda-forge
expat                     2.5.0                h6a678d5_0  
gcc_impl_linux-64         11.2.0               h1234567_1  
gcc_linux-64              11.2.0               h5c386dc_0  
gdbm                      1.18                 hd4cb3f1_4  
gettext                   0.21.0               h39681ba_1  
git                       2.40.1          pl5340h36fbf9e_1  
git-filter-repo           2.38.0             pyhd8ed1ab_0    conda-forge
gmp                       6.2.1                h295c915_3  
gxx_impl_linux-64         11.2.0               h1234567_1  
gxx_linux-64              11.2.0               hc2dff05_0  
icu                       58.2              hf484d3e_1000    conda-forge
idna                      3.4             py311h06a4308_0  
jsonpatch                 1.32               pyhd3eb1b0_0  
jsonpointer               2.1                pyhd3eb1b0_0  
kernel-headers_linux-64   3.10.0              h57e8cba_10  
krb5                      1.20.1               h143b758_1  
ld_impl_linux-64          2.38                 h1181459_1  
libcurl                   8.4.0                h251f7ec_0  
libedit                   3.1.20221030         h5eee18b_0  
libev                     4.33                 h516909a_1    conda-forge
libffi                    3.4.4                h6a678d5_0  
libgcc-devel_linux-64     11.2.0               h1234567_1  
libgcc-ng                 11.2.0               h1234567_1  
libgomp                   11.2.0               h1234567_1  
libnghttp2                1.57.0               h2d74bed_0  
libsodium                 1.0.18               h36c2ea0_1    conda-forge
libssh2                   1.10.0               hdbd6064_2  
libstdcxx-devel_linux-64  11.2.0               h1234567_1  
libstdcxx-ng              11.2.0               h1234567_1  
libuuid                   1.41.5               h5eee18b_0  
libxml2                   2.10.4               hcbfbd50_0  
ncurses                   6.4                  h6a678d5_0  
openssl                   3.0.11               h7f8727e_2  
packaging                 23.1            py311h06a4308_0  
pcre2                     10.42                hebb0a14_0  
perl                      5.32.1          1_h7f98852_perl5    conda-forge
pip                       23.2.1          py311h06a4308_0  
pluggy                    1.0.0           py311h06a4308_1  
pycosat                   0.6.6           py311h5eee18b_0  
pycparser                 2.21               pyhd3eb1b0_0  
pygithub                  2.1.1              pyhd8ed1ab_0    conda-forge
pyjwt                     2.8.0              pyhd8ed1ab_0    conda-forge
pynacl                    1.5.0           py311h5eee18b_0  
pyopenssl                 23.2.0          py311h06a4308_0  
pysocks                   1.7.1           py311h06a4308_0  
python                    3.11.5               h955ad1f_0  
python-dateutil           2.8.2              pyhd8ed1ab_0    conda-forge
python_abi                3.11                    2_cp311    conda-forge
pyyaml                    6.0             py311h5eee18b_1  
readline                  8.2                  h5eee18b_0  
reposurgeon               4.35                          0    dnachun
requests                  2.31.0          py311h06a4308_0  
ruamel.yaml               0.17.21         py311h5eee18b_0  
ruby                      3.1.4                h359c5ee_0  
setuptools                68.0.0          py311h06a4308_0  
six                       1.16.0             pyh6c4a22f_0    conda-forge
sqlite                    3.41.2               h5eee18b_0  
sysroot_linux-64          2.17                h57e8cba_10  
tk                        8.6.12               h1ccaba5_0  
tqdm                      4.65.0          py311h92b7b1e_0  
truststore                0.8.0           py311h06a4308_0  
typing-extensions         4.8.0                hd8ed1ab_0    conda-forge
typing_extensions         4.8.0              pyha770c72_0    conda-forge
tzdata                    2023c                h04d1e81_0  
urllib3                   1.26.16         py311h06a4308_0  
wheel                     0.41.2          py311h06a4308_0  
wrapt                     1.14.1          py311h5eee18b_0  
xz                        5.4.2                h5eee18b_0  
yaml                      0.2.5                h7b6447c_0  
zlib                      1.2.13               h5eee18b_0  
zstandard                 0.19.0          py311h5eee18b_0  
```
Rather than using the `~/.bashrc` edits added by `conda init`, the following convenience function is added to `~/.bashrc` and used instead:
```
conda_env_tractive() {
    my_conda_env=${1:-/g/data/tm70/pcl851/envs/tractive}
    my_conda_setup="$("${my_conda_env}/bin/conda" 'shell.bash' 'hook' 2> /dev/null)"
    if [ $? -eq 0 ]; then
        eval "$my_conda_setup"
    else
        if [ -f "${my_conda_env}/etc/profile.d/conda.sh" ]; then
            . "${my_conda_env}/etc/profile.d/conda.sh"
        else
            export PATH="${my_conda_env}/bin:$PATH"
        fi
    fi
}
```
Additionally, the following Ruby gems are installed, including `ruby` and `tractive`:
```
$ gem list

*** LOCAL GEMS ***

abbrev (default: 0.1.0)
activesupport (7.1.1)
base64 (default: 0.1.1)
benchmark (default: 0.2.0)
bigdecimal (default: 3.1.1)
bundler (default: 2.3.26)
cgi (default: 0.3.6)
concurrent-ruby (1.2.2)
connection_pool (2.4.1)
csv (default: 3.2.5)
date (default: 3.2.2)
delegate (default: 0.2.0)
did_you_mean (default: 1.6.1)
digest (default: 3.1.0)
domain_name (0.5.20190701)
drb (default: 2.1.0)
english (default: 0.7.1)
erb (default: 2.2.3)
error_highlight (default: 0.3.0)
etc (default: 1.3.0)
fcntl (default: 1.0.1)
fiddle (default: 1.1.0)
fileutils (default: 1.6.0)
find (default: 0.1.1)
forwardable (default: 1.3.2)
getoptlong (default: 0.1.1)
graphql (1.13.3)
graphql-client (0.18.0)
http-accept (1.7.0)
http-cookie (1.0.5)
i18n (1.14.1)
io-console (default: 0.5.11)
io-nonblock (default: 0.1.0)
io-wait (default: 0.2.1)
ipaddr (default: 1.2.4)
irb (default: 1.4.1)
json (default: 2.6.1)
logger (default: 1.5.0)
mime-types (3.5.1)
mime-types-data (3.2023.1003)
minitest (5.20.0)
mutex_m (default: 0.1.1)
mysql2 (0.5.5)
net-http (default: 0.3.0)
net-protocol (default: 0.1.2)
netrc (0.11.0)
nkf (default: 0.1.1)
observer (default: 0.1.1)
open-uri (default: 0.2.0)
open3 (default: 0.1.1)
openssl (default: 3.0.1)
optparse (default: 0.2.0)
ostruct (default: 0.5.2)
ox (2.14.17)
pathname (default: 0.2.0)
pp (default: 0.3.0)
prettyprint (default: 0.1.1)
pstore (default: 0.1.1)
psych (default: 4.0.4)
racc (default: 1.6.0)
rdoc (default: 6.4.0)
readline (default: 0.0.3)
readline-ext (default: 0.1.4)
reline (default: 0.3.1)
resolv (default: 0.2.1)
resolv-replace (default: 0.1.0)
rest-client (2.1.0)
rinda (default: 0.1.1)
ruby (0.1.0)
ruby2_keywords (default: 0.0.5)
securerandom (default: 0.2.0)
sequel (5.73.0)
set (default: 1.0.2)
shellwords (default: 0.1.0)
singleton (default: 0.1.1)
sqlite3 (1.6.7 x86_64-linux)
stringio (default: 3.0.1)
strscan (default: 3.0.1)
syslog (default: 0.1.0)
tempfile (default: 0.1.2)
thor (1.2.2)
time (default: 0.2.2)
timeout (default: 0.2.0)
tmpdir (default: 0.1.2)
tractive (1.0.25)
tsort (default: 0.1.0)
tzinfo (2.0.6)
un (default: 0.2.0)
unf (0.1.4)
unf_ext (0.0.8.2)
uri (default: 0.12.1)
weakref (default: 0.1.1)
yaml (default: 0.2.0)
zlib (default: 2.1.1)
```
Note that `ruby` is installed twice, first via `conda install` and then via `gem install`.

The `ruby` installation also needs a symbolic link for `ruby` as follows (or similar):
```
ln -s /g/data/tm70/pcl851/envs/tractive/bin/ruby /g/data/tm70/pcl851/envs/tractive/share/rubygems/bin/ruby
```