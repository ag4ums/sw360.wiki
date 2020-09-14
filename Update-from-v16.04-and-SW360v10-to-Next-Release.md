*work in progress*

## Overview

1. Make a backup
2. Execute sw360 migration scripts from 19 to 21
3. save mod_mellon files for apache config, actually, save entire /etc/apache2 folder
4. do do release upgrade
5. add openjdk11 update java home, optionally remove openjdk8
6. add old config file contents to apache2 new config files
7. update postgresql
8. migrate postgresql database https://stackoverflow.com/questions/47029055/how-do-i-upgrade-my-postgresql-9-5-to-9. postgresql-10-on-ubuntu-16-04
9. couchdb update
10. remove test databases
11. couchup running
12. update thrift (uninstall & install the new)
13. prepare 7.3.3 dbupgrade tool (setup the three config files)
14. run liferay update utility
15. add portal-ext.properties to now liferay_install locationf rom old liferay
16. copy data/document_library
17. update /etc/ini.d/tomcat with new path
18. update liferay_install variable
19. add libtrift for java in deploy https://repo1.maven.org/maven2/org/apache/thrift/libthrift/0.13.0/libthrift-0.13.0.jar
20. add java libraries into deploy from modules of old liferay
21. store old configuration.ini file inside the web app.
22. add couchdb-lucene patched (do not take it from old, must be 2.1)
23. login with setup user
24. disable e-mail verificatiopn (in user authentication control panel area of instance settings)
25. Enable jquery and font awesome

## Introduction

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

So, the postgresql must stay in fact, because the migration tool needs to be executing on a running postgresql 9.5 instance. Just having popstgresql 10 and a database from psotgresqlö 9.5 will not work.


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
 



