## Introduction

We are covering the update for ubuntu 18.04 LTS here, because that is our main / agreed base system for running sw360. sw360 may run on a varienty of other linux distributions or OSes such as macosx, but in order to avoid problem we agreed on having a reference OS, which are the ubuntu long term releases. The author of this guide also uses macosx and homebrew which also works fairly well.

## Overview

The installation consists of quite some tasks, as an overview:

5. Java 11
6. Postgresql, if we want to use it instead of hypersonic db
7. CouchDB 2.X
8. Thrift to 0.13, required
9. Liferay CE 7.3.3
10. Adjust `/etc/ini.d/tomcat` with path of new liferay
13. Adjust `$liferay_install` variable
14. add Java prerequisites to OSGi container
15. Install couchdb-lucene
16. Deploy new version of sw360
17. Go ahead with Liferay steps

## Initial steps

In order to "calibrate the system" just run the update / upgrade cycle once:

`# sudo apt update`

`# sudo apt upgrade`

## PostgreSQL

You can go ahead install postgresql 10:

`sudo apt install postgresql-10`

The configuration for Liferay will come later.

## CouchDB

CouchDB is not part of the Ubuntu package management anymore. Thus, you need to add the Apache CouchDB package repository to install it, first the key for signing:

`curl -L https://couchdb.apache.org/repo/bintray-pubkey.asc | sudo apt-key add -`

The add the repo to the sources:

`echo "deb https://apache.bintray.com/couchdb-deb bionic main" | sudo tee -a /etc/apt/sources.list`

Then, add its contents to the package database by updating apt:

`sudo apt-get update -y`

Ultimately install CouchDB, we tried with 2.1.2 install:

`sudo apt-get install -y couchdb=2.1.2~bionic`

The installer will ask a couple of questions:

1. Bind address: for CouchDB and SW360 `127.0.0.1` (localhost) is a good bind address, if you would like to access the server from a remote computer because your sw360 runs as a server in the network, you would need to change accordingly.
2. Admin user: For fresh installation for sure a very good idea. You can set the password at sw360 for CouchDB in `couchdb.properties` and place it centrally in `/etc/sw360`

In case you added an admin accidentally and would like to remove it, 

## Thrift

For thrift, we need version 0.13. The installation script in `scripts/install-thrift.sh` will help you:

`sudo ./install-thrift.sh`

In case there is thrift in the package management of the OS you re running on, just make sure, you have version 0.13

## From OpenJDK 8 to 
First check, what is installed.

`# sudo apt list openjdk* --installed`

Then you could check what is available:

`# sudo apt list openjdk*`

And install OpenJDK 11

`# sudo apt install openjdk-11-jdk`

Then the `$JAVA_HOME` needs to be updated, most likely in `/etc/environment`. Please check for your installation how to set the `$JAVA_HOME` correctly.

## Liferay CE 7.3.3

Download Liferay from this link and unpack it, ideally in the `/opt` directory, so resulting path would look like `/opt/liferay-ce-portal-7.3.3-ga4`.

Then, you need to update the `$LIFERAY_INSTALL` in `/etc/environment` from `LIFERAY_INSTALL=/opt/liferay-portal-7.2.0-ga1/
` to `LIFERAY_INSTALL=/opt/liferay-ce-portal-7.3.3-ga4.

### Migration of existing database

First, you will need to copy the `portal-ext.properties` from the old liferay folder to the new liferay folder (or new `$LIFERAY_HOME`):

`cp /$old-liferay/portal-ext.properties $LIFERAY/portal-ext.properties

For a version upgrade from Liferay CE 7.2 to Liferay 7.3, migration scripts must be applied, they are located in `$LIFERAY_HOME/
tools/portal-tools-db-upgrade-client`. From there the following files needs to be adapted:

* `app-server.properties`: most likely uncomment tomcat, because we re using liferay with tomcat.
* `portal-upgrade-database.properties`: uncomment postgresql section and add database user, default from installation is `liferay/liferay`, or it is stored in `portal-ext.properties` right where the JDBC driver is selected.
* `portal-upgrade-ext.properties`: just the liferay home, you can leave it as it is

If everything is done (and the postgresql migration took place), execute:

`./db_upgrade.sh`

It should return a battery of `INFO` log level messages end with:

```
Completed Liferay core upgrade process in 96 seconds
Checking to see if all upgrades have completed... done.
```

### More Migration

The liferay migration covers apparently only the database, but not the files in the `$LIFERAY_HOME/data` folder. It would have been nicer, if that would have been covered too. Instead these must be copied manually. In fact, for the migration, it is advised to copy only the `/old-liferay/data/document_library` to the new location. Something like (different pwd ...):

`cp -r _attic/liferay-portal-7.2.1-ga2/data/document_library/ liferay-ce-portal-7.3.3-ga4/data/`

### Auto Start

For auto start, you need an according init.d entry. It could be a file like `/etc/init.d/tomcat`. The file could be created if not there already, with the following contents:

```
#!/bin/bash

### BEGIN INIT INFO
# Provides:        tomcat7
# Required-Start:  $network
# Required-Stop:   $network
# Default-Start:   2 3 4 5
# Default-Stop:    0 1 6
# Short-Description: Start/Stop Tomcat server
### END INIT INFO

PATH=/sbin:/bin:/usr/sbin:/usr/bin

start() {
 su -l siemagrant -c /opt/liferay-portal-7.3.3-ga4/tomcat-9.0.33/bin/startup.sh
}

stop() {
 su -l siemagrant -c /opt/liferay-portal-7.3.3-ga4/tomcat-9.0.33/bin/shutdown.sh
}

case $1 in
  start|stop) $1;;
  restart) stop; start;;
  *) echo "Run as $0 <start|stop|restart>"; exit 1;;
esac
```

Te user `siemagrant` is used in the sw360vagrant project. it is the username of the user where the liefray / sw360 server should run under. In the ideal case, it is unprivileged user.

### Adjust Memory

When you have downloaded the liferay distribution, Tomcat is likely configured with very basic memory settings. For trying sw360, the standard memory settings are OK. But of course, the memory settings in `$LIFERAY_HOME/tomcat-X.0.XX/bin/setenv.sh` should be adapted again.

## Install Prerequisites

For old installations, libtrfit is not there (which causes an error at container startup), it should be downloaded and deployed:

```
wget https://repo1.maven.org/maven2/org/apache/thrift/libthrift/0.13.0/libthrift-0.13.0.jar
mv libthrift-0.13.0.jar $LIFEARY_HOME/deploy/
```

The the existing prerequisites needs to be copied from the `osgi/modules` from the old liferay installation:

```
cp commons-lang-2.4.jar $LIFERAY_HOME/deploy
cp commons-io-2.6.jar $LIFERAY_HOME/deploy
cp commons-csv-1.4.jar $LIFERAY_HOME/deploy
cp commons-collections4-4.1.jar $LIFERAY_HOME/deploy
cp commons-codec-1.12.jar $LIFERAY_HOME/deploy
cp commons-logging-1.2.jar $LIFERAY_HOME/deploy
cp gson-2.8.5.jar $LIFERAY_HOME/deploy
cp guava-21.0.jar $LIFERAY_HOME/deploy
cp jackson-annotations-2.9.8.jar $LIFERAY_HOME/deploy
cp jackson-core-2.9.8.jar $LIFERAY_HOME/deploy
cp jackson-databind-2.9.8.jar $LIFERAY_HOME/deploy
```

## Install Couchdb Lucene

SW360 uses for searching the contents of the couchdb databases a lucene-based server named couchdb-lucene. The main thing is that it requires pathing for the use in the normal SW3360 setups. The reason for the patch is that the developers presume that couchdb-lucene runs as the only component in the application server, while in the sw360 setup, there is a setup in which couchdb-lucene runs along with other components in the same application container.

Start with downloading the couchdb-lucene and rename the archive so the resulting URL path element will be `couchdb-lucene`:

`wget https://github.com/rnewson/couchdb-lucene/archive/v2.1.0.tar.gz ./couchdb-lucene.tar.gz`

Please refer to the script in sw360vagrant how to apply the patch to couchdb-lucene:

https://github.com/sw360/sw360vagrant/blob/master/shared/scripts/install-lucene.sh

Please note that the patching issue is well known in the project and it is unclear why it is not merged:

* https://github.com/rnewson/couchdb-lucene/issues/161 "allow context-root other than "/" when running in servlet container"
* https://github.com/rnewson/couchdb-lucene/pull/162
* https://github.com/rnewson/couchdb-lucene/pull/152

Now, for CouchDB 2.X the hook for integration of a search component has chaned compared to CouchDB 1.X. Accordingly, the old couchdb-lucene component must be replaced with the latest version.

## Deploy New SW360

You will need to checkout new Java-11 based version of the SW360, which is either tagged version 11 or some few commits before that. Then build in the sw360 project root using:

`mvn clean install -DskipTests`

This will install new artfacts, such as lib-datahandler in your maven repostiory. Then apply in the same:

`mvn clean package -P deploy -Dbase.deploy.dir=. -Dliferay.deploy.dir=/opt/liferay-ce-portal-7.3.3-ga4/deploy/ -Dbackend.deploy.dir=/opt/liferay-ce-portal-7.3.3-ga4/tomcat-9.0.33/webapps/ -Drest.deploy.dir=/opt/liferay-ce-portal-7.3.3-ga4/tomcat-9.0.33/webapps/ -DskipTests`

Skipping tests has the reason that usually, the sw360 is tested in the CI and thus, local tests are note necessary, if the code has not been changed locally. Note that the REST API documentation framework is based on building test cases and thus for deploying a version with REST API documentation, tests should be executed:

```
cd rest
mvn clean package -P deploy -Dbase.deploy.dir=. -Dliferay.deploy.dir=/opt/liferay-portal-7.3.3-ga4/deploy/ -Dbackend.deploy.dir=/opt/liferay-portal-7.3.3-ga4/tomcat-9.0.33/webapps/ -Drest.deploy.dir=/opt/liferay-portal-7.3.3-ga4/tomcat-9.0.33/webapps/
```

## Final Steps in Liferay

Liferay CE 7.3 bring some changes that still require manually applied settings to the running liferay server. Thus, you could start the liferay server or just restart the entire machine. The following two things need to be adaptedin liferay after successful startup in order to get the migration done:

1. The automatic verification of e-mail adresses maybe be needed to be switched off, because it kicks in also for existing users. This can be done in "Control Panerl" -> "Instance Settings" -> "User Authentication" -> ""

2. The JavaScript components jquery and fontawesone (that come with liferay) must be manually enabled now. For this got into "Control Panel" -> "System Settings" -> "Thrid Party". and from then select the two JavaScript components from the left and enable them accordingly.

