*work in progress*

We are covering the update for ubuntu here, because that is our main / agreed base system for running sw360. sw360 may run on a varienty of other linux distributions or OSes such as macosx, but in order to avoid problem we agreed on having a reference OS, which are the ubuntu long term releases.

With the update to Java 11, we upgraded from Ubuntu 16.04 to Ubuntu 18.04, both LTS version. This OS is used for example by the https://github.com/sw360/sw360vagrant project.

So the update covers the following:

| orign  | target  |
|---|---|
| Ubuntu 16.04 LTS  | Ubuntu 18.04 LTS  |
| CoucbdDB 1.X (comes with Ubuntu)  | CouchDB 2.X (not with Ubuntu anymore) |
| Postgresql 9.X (comes with Ubuntu)  | Postgresql 10.X  (comes with Ubuntu)  |
| OpenJDK 8 (comes with Ubuntu) | openJDK 11 (comes with Ubuntu) |


### Initial steps

In order to "calibrate the system" just run the update / upgrade cycle once:

`# apt update`

`# apt upgrade`

### Ubuntu Release Upgrade

There is maybe the remark to overwrite the current apache configuration. We propose to keep the currently installed apache files.

`# sudo do-release-upgrade`

Answer "yes" for the download of packages and also confirm the update of the glibc, of course. Update the `system.conf`(install maintainer's version), depending on if you actually edited this. Some for `sysctl.conf`.

#### Manual Update of PostgreSQL

For some strange reason, the existing 9.5 will not be upgraded, instead this message comes:

```
 Obsolete major version 9.5                                                                                                                                              │
 │                                                                                                                                                                         │
 │ The PostgreSQL version 9.5 is obsolete, but the server or client packages are still installed. Please install the latest packages (postgresql-10 and                    │
 │ postgresql-client-10) and upgrade the existing  clusters with pg_upgradecluster (see manpage).                                                                          │
 │                                                                                                                                                                         │
 │ Please be aware that the installation of postgresql-10 will automatically create a default cluster 10/main. If you want to upgrade the 9.5/main cluster, you need to    │
 │ remove the already existing 10 cluster (pg_dropcluster --stop 10 main, see manpage for details).                                                                        │
 │                                                                                                                                                                         │
 │ The old server and client packages are no longer supported. After the existing clusters are upgraded, the postgresql-9.5 and postgresql-client-9.5 packages should be   │
 │ removed.                                                                                                                                                                │
 │                                                                                                                                                                         │
 │ Please see /usr/share/doc/postgresql-common/README.Debian.gz for details.
```

After installation pls see what is the status:

`sudo apt list postgre* --installed`

It could return something like this:

```
postgresql/bionic-updates,bionic-security,now 10+190ubuntu0.1 all [installed]
postgresql-10/bionic-updates,bionic-security,now 10.14-0ubuntu0.18.04.1 amd64 [installed,automatic]
postgresql-9.5/now 9.5.23-0ubuntu0.16.04.1 amd64 [installed,local]
postgresql-client-10/bionic-updates,bionic-security,now 10.14-0ubuntu0.18.04.1 amd64 [installed,automatic]
postgresql-client-9.5/now 9.5.23-0ubuntu0.16.04.1 amd64 [installed,local]
postgresql-client-common/bionic-updates,bionic-security,now 190ubuntu0.1 all [installed,automatic]
postgresql-common/bionic-updates,bionic-security,now 190ubuntu0.1 all [installed,automatic]
postgresql-contrib-9.5/now 9.5.23-0ubuntu0.16.04.1 amd64 [installed,local]
```

So, remove the postgresql 9.5:

`sudo apt remove postgresql-9.5`


#### Keeping More Seetings Files

**apache.conf:** Keep also the mod security conf files that are asked to update during installation

**sshd:** Changes on the ssh / sshd conf files should be kept in case you have setup up dome remote public priovate key login (sually the case for server installation). Otherwise you re locked out maybe.

**Maven:** if you changes maven, for example with your proxy settings, keep it too.

In general, whenever there is functionality you need, consider keeping existing settings fiels.

#### Clean Up

Again, In order to "calibrate the system" you copuld run the update / upgrade cycle once:

`# apt update`

`# apt upgrade`

It will list a large number of packages to be removed and thus it  cleans up the system. But it should be executed at the end, because it would remove the exitsing couchdb installation.

#### From Java 8 to Java 11

First check, what is installed.

`# sudo apt list openjdk* --installed`

Then you could check what is available:

`# sudo apt list openjdk*`

It should be that OpenJDK 8 is installed and both OpenJDK 8 and 11 are available. Then, remove the OpenJDK 8 and install 11:

```
sudo apt remove openjdk-8-jdk
sudo apt remove openjdk-8-jre
sudo apt remove openjdk-8-jdk-headless
sudo apt remove openjdk-8-jre-headless
```

check if nothing is installed:

`# sudo apt list openjdk* --installed`

Then install the openjdk-11-jdk

`# sudo apt install openjdk-11-jdk`
 



