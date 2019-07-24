## DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT

***


# Quick overview:
1. Make a backup
1. Deploy Liferay 7.2 to your instance
1. Upgrade Liferay database
1. Adapt sw360.properties
1. Bring other property files on place
1. Start Liferay
1. Deploy needed dependencies as OSGi modules
1. Deploy SW360

# Details

## Make a backup
You really should know how to backup your installation. In doubt, make a backup of at least the following things:
    * Your Liferay installation folder
    * /etc/sw360
    * Your Liferay database

## Deploy Liferay 7.2 to your instance
1. Stop your current Liferay installation
1. Download Liferay from (https://sourceforge.net/projects/lportal/files/Liferay%20Portal/7.2.0%20GA1/liferay-ce-portal-tomcat-7.2.0-ga1-20190531153709761.tar.gz/download)
1. Extract it to the folder you whish Liferay to start from. This folder will be called `LIFERAY_INSTALL` during the rest of the guide.
1. Do not start Liferay yet. If you do, you'll get the following exception:
   ```
   2019-07-23 07:28:14.213 ERROR [main][MainServlet:298] java.lang.RuntimeException: You must first upgrade to Liferay Portal 7200
    ```

## Upgrade Liferay database
Source: https://portal.liferay.dev/docs/7-1/deploy/-/knowledge_base/d/running-the-upgrade

1. Go to `LIFERAY_INSTALL/tools/portal-tools-db-upgrade-client/`
1. Modify the following property files according to your needs:
    * `app-server.properties`
    * `portal-upgrade-database.properties`
    * `portal-upgrade-ext.properties`
1. Start the upgrade tool by executing the following command:
    ```
    ./db_upgrade.sh
    ```
The upgrade should run without any errors.

## Adapt sw360.properties
The only property file that has change is sw360.properties. The main changes are:
    * 



***

## DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT