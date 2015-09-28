### 1. Download dependencies

In order to avoid excessive Internet downloads, it is either required to download some packages before starting to build boxes. That way, those files are not re-downloaded each time a  new box is created. To start the downloads, run the following script:

```
./download-packages.sh
```

(wget is used, might not work under Windows, but the files can also be downloaded manually)

The packages that are downloaded are:

* Apache Tomcat 7.0.54
* Apache Solr 4.6.1
* Liferay 6.1.1-GA2

... or later, whenever a new base box is generated.

### 2. Generate base box

In short, to generate the base box, simply do:

```
>cd generate-box
>./generate_box.sh
```

This can take a while, but the the sw360-base box will be created, installed and ready
to use.

In a bit longer, the generate_box script creates a new box based on a standard Ubuntu  12.04 or 14.04 box. Puppet then installs the required aptitude packages (openjdk-6-jdk, curl, couchdb, maven, gitcore), creates a new user "siemagrant" and add a ssh key to it, so that the box can be accessed by ssh logging without password.

### 3. Provision a new box


With this step, a new box is created from the sw360-base box and is configured to allow
for the deployment of SW360. To that end, simply execute:

```
>cd sw360-main
>vagrant up
```

The provisioning of the box (via puppet) unpack liferay, tomcat7 and solr. It also configures those three and couchdb for the purpose of SW360 (port, paths, admin passwords, ...)

In principle, another base box can be used, as long as the required packages are installed (see above) and if the Vagrantfile is modified to contain the correct log-in information for the siemagrant user.

### 4. Installing and deploying SW360

The next step is building and deploying SW360 proper. To do so, ssh to the newly created box and run the "sw360-install.sh" script.

```
>vagrant ssh
>./sw360-install.sh
```

This script gets the code from BitBucket / Guthub / or any other configured repo, compiles it with maven and then deploys it using either tomcat:deploy or liferay:deploy. It also starts the tomcat instance for the backend
and the Liferay instance for the front end.

### 5. Deploying the SW360 layout to Liferay

The last step is to manually deploy the site layout into Liferay (as sadly automatic
deployment is not working). To that end, log in to the Liferay instance (127.0.0.1:8080),
the default password is "sw360" but it can be modified in the Puppet configuration. Check
whether the SW360 is present in Liferay. If it is not, restart the Liferay instance. 

```
>/opt/liferay-portal-6.1.2-ce-ga3/tomcat-7.0.40/bin/shutdown.sh 
>/opt/liferay-portal-6.1.2-ce-ga3/tomcat-7.0.40/bin/startup.sh 
```

Then, go to Control Panel/SW360/Site Pages then click "Import" on that window and import
the "./shared/sw360/sw360_liferay.lar", then check the option "Delete missing pages" and
click "Import". Your SW360 is now ready!

### Extra: Important files and scripts in for deployment

./generate_box/Vagrantfile : Tell Vagrant to generate a standard 'hashicorp/precise32'
box and to call the two provisioning.

./generate_box/scripts/bootstrap_puppet.sh : Manually update Puppet to a more recent
version, so that needed functionality is present when running the Puppet provisioning.

./generate_box/manifests/default.pp : Configuration of the base box, include required
apt-get packages and the configuration of the siemagrant user (password & SSH key)

./generate_box/generate-box.sh : Script to generate the base box

./shared/packages/dependencies.zip : ActiveMQ dependencies for Tomcat

./shared/sw360/testdb.couch : CouchDB database to deploy for SW360

./shared/sw360/sw360_liferay.lar : SW360 site layout - to import in Liferay

./shared/private_key_vagrant
./shared/private_key_vagrant : Key pair for SSH authentification of the siemagrant user

./shared/sw360_rsa
./shared/sw360_rsa.pub : Key pair for BitBucket deployment

./sw360-main/Vagrantfile : Tell Vagrant to use the sw360-base box and to login as
siemagrant using the provided private key.

./sw360-main/sw360-install.sh : Download, compile and deploy SW360 (to run on a
provisioned VM)

./sw360-main/backup-m2repo.sh : Backup the ~/.m2 folder on the VM so that maven does not
need to download all artefacts each time a VM is created.

./sw360-main/manifests/default.pp : Puppet provisioning for the VM, look there to set the
port/passwords/... that are relevant for the configuration.

./sw360-main/modules/sw360/templates/* : Here are the template files for all configuration
files used by puppet. Template here means that some parameters can be personalized in
Puppet, such as passwords or ports.

./download-packages.sh Downloads all the external dependencies