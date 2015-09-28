Welcome to the sw360portal wiki!

### Documentation

1. For development, please see the [README.md](https://github.com/siemens/sw360/blob/master/README.md) file of the project first.
1. Then check the pages on the right widget of pages. Not every page there has a link on this page!

### Setup and installation: vagrant-based

In order to install sw360 you would need the following prerequisites:

* VirtualBox
* Vagrant
* Presumeably a git client

Getting the Software: the software itself will be fetched using the vagrant-based deplyoment. In order to prepare this, you would need to: 

1. Please get first the virtual box VM,  [sw360-trusty.box](...)
2. Add this box to your list of boxes in vagrant (see: [Vagrant documentation](http://docs.vagrantup.com/v2/boxes.html))
3. Check the vagrant scripts in the deployment folder
4. Go into the ```Vagrantfile``` and apply the desired changes, for example, which branch to check out (= master in the usual case) and other adaptations (RAM, number of CPUs etc):
5. Add a database file [sw360db.couch](...) to ```\shared\sw360\```
5. Do ```vagrant up```

More details on the vagrant file elements are [here](Vagrant-File).

There is more behind the Vagrant deployment, see more information [here](Vagrant-Details).

### Portal Deployment: Further Steps

Once the vagrant deployment is ready, a couple of additional steps need to be applied:

1. [Setup liferay / sw360](Setup Liferay)
2. [Setup of connection with Fossology](Setup Fossology)
3. [Setup Secure Deployment](Setup Secure Deployment)

### Setup and installation: Source-based

### Deployment basics

1. Always start Backend before Liferay, shutdown Liferay before Backend.
2. Check the logs:
   ```
   tail -f -n 1000 /opt/apache-tomcat-X.Y.Z/logs/catalina.out
   tail -f -n 1000 /opt/liferay-ga2-.../apache-tomcat-X.Y.Z/logs/catalina.out
   ```
3. Liferay needs a while until uploaded. Wait a little and check the liferay log (and / or the CPU utilization).
4. It is a security feature that liferay / sw360 server should not be able to access the Internet.
5. Run the config with 8GB of RAM and 4 cores, if possible, check the liferay dashbord in case.

More tips can be found on the [Dev Troubleshooting](Dev Troubleshooting) page.

### Developer Topics

1. [Configuration of the Test Server](Deployment Server Config)
2. [Development tips and hints](Development-Tips)
3. [FOSSology Integration](Dev Fossology Integration)