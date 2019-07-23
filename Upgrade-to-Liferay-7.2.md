## DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT

***
Source: https://portal.liferay.dev/docs/7-1/deploy/-/knowledge_base/d/running-the-upgrade

# Quick overview:
1. Make a backup first
1. Stop Liferay
1. Preserve your property files and delete the old deployment
1. Deploy Liferay 7.2 to your instance
1. Start Liferay
1. Deploy needed dependencies as OSGi modules
1. Deploy SW360

# Details

## Deploy Liferay 7.2 to your instance
1. Download Liferay from (https://sourceforge.net/projects/lportal/files/Liferay%20Portal/7.2.0%20GA1/liferay-ce-portal-tomcat-7.2.0-ga1-20190531153709761.tar.gz/download)
1. Extract it to the folder you whish Liferay to start from. This folder will be called `LIFERAY_INSTALL` during the rest of the guide.

## Upgrade database
1. Go to <install_directory>/tools/.../
1. Modify property files
1. Start the upgrade tool

***

## DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT DRAFT