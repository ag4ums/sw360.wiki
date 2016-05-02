Welcome to the sw360portal wiki!

### Documentation

1. For development, please see the [README.md](https://github.com/siemens/sw360/blob/master/README.md) file of the project first.
1. Check the pages on the right widget of pages. Not every page there has a link on this page!
1. See the sections below

### Using sw360

For using the sw360 as a user, please see the following basic workflows:

1. Basic workflows for [creating a component, release and projects](https://github.com/sw360/sw360portal/wiki/User-Workflows:-sw360).
1. Workflow how [FOSSology and sw360](https://github.com/sw360/sw360portal/wiki/User-Workflows:-sw360-and-FOSSology) play together.
1. Find information about the [role and access model](https://github.com/sw360/sw360portal/wiki/Dev-Role-Authorisation-Model)
1. If you are interested in the concept about [moderation requests](https://github.com/sw360/sw360portal/wiki/Dev-Moderation-Requests), read the documentation here.

### Deployment: how to install and setup sw360

In order to install sw360, you can choose between two ways:

* Use the Vagrant-based installation. Please refer to the [sw360 vagrant project](https://github.com/sw360/sw360vagrant) and the included Readme file. Basic prerequisites are
 * VirtualBox
 * Vagrant
 * Presumeably a git client
* You could install the sw360portal project natively on the machine. This will require more work in order to install the prerequisites. The above mentioned vagrant project documents very precisely what to do in order to install the sw360portal.

### Portal Deployment: Further Steps

Once the vagrant deployment is ready, a couple of additional steps need to be applied:

1. [Setup liferay / sw360](Deploy Liferay)
1. [Setup of connection with Fossology](Deploy FOSSology)
1. [Setup Secure Deployment](Deploy-Secure-Deployment)
1. [More information on how to user sw360vagrant on Windows](Deploy sw360 on Windows (with Vagrant))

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