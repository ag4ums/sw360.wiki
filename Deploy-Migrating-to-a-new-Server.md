The following scenario:

There is an existing machine with sw360 installed. However, the machine requires a new installation from scratch. The contents of the server A should be moved to a new server B. This article will explain what to do.

### Getting Data from Server A

There are several section to preserve as **special** data and configuration.

#### User Setup

The users can be exported from the current instance using the CSV download from the users pages in the sw360 admin menue. The reason why an export of the users is required is the password: If a user has changed the password, the changed password is unknown and cannot be set to a default value again (would be confusing to the user). 

With the CSV export the password that users have set for themselves is exported as hash value. Thus the passwords of the users are preserved for the import to a new server.

#### Configuration files

The main services that require special configuration file handling are:

* **sw360-portlets**: There is the sw360properties and some configuration files
* **fossology service**: there is the configuration where the fossology server is and the keys for logging in
* **moderation service**: There is configuration for the e-mail sending fr example.

There are configuration files in all services, please check if you have more files to preserve for migration. Usually these are set at deployment of the vagrant in an uniform manner, so no special handling would be required in normally.

As a step you could copy these to some preserving location.

#### Database

