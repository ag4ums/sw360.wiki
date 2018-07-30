### Introduction

tbd config fiels. <br>
.....

List of all applicable property files in sw360:
- sw360.properties
- fossology.properties
- couchdb.properties
- search.properties
- orgmapping.properties
- mail.properties
- databasetest.properties



### sw360.properties (/etc/sw300/sw360.properties)

The following table shall give an overview about the specific sw360 properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| backend.url | http://127.0.0.1:8080 | desc |
| cvesearch.vendor.threshold | 1 | desc |
| cvesearch.product.threshold | 0 | desc |
| cvesearch.cutoff | 6 | desc |
| combined.cli.parser.external.id.correlation.key | |desc |
| schedule.cvesearch.firstOffset.seconds | 0 | desc |
| schedule.cvesearch.interval.seconds | (24*60*60) | desc |
| autostart | | desc |

| rest.write.access.usergroup | SW360_ADMIN | desc |
| rest.access.token.validity.seconds  | 3600 | desc |
| rest.security.client.id  | sw360-trusted-client | desc |
| rest.security.client.secret  | sw360-secret | desc |


### fossology.properties (/etc/sw300/fossology.properties)

The following table shall give an overview about the specific fossology properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| fossology.host | localhost | desc |
| fossology.port | 22 | desc |
| fossology.user | sw360 | desc |
| fossology.key.file | /fossology.id_rsa | desc |
| fossology.key.pub.file | [fossology.key.file] + ".pub" | desc |


### couchdb.properties (/etc/sw300/couchdb.properties)

The following table shall give an overview about the specific couchdb properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| couchdb.url | http://localhost:5984 | desc |
| couchdb.database | sw360db | desc |
| couchdb.user | | desc |
| couchdb.password | | desc |
| couchdb.userdb | sw360users | desc |
| couchdb.attachments | sw360attachments desc |
| couchdb.fossologyKeys | sw360fossologyKeys | desc |
| couchdb.vulnerability_management | sw360vm | desc |
| lucenesearch.limit | 25 | desc |
| lucenesearch.leading.wildcard | false | desc |



### search.properties (/etc/sw300/search.properties)

The following table shall give an overview about the specific search properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| search.name.max.length | 64 | desc |


### orgmapping.properties (/etc/sw300/orgmapping.properties)

The following table shall give an overview about the specific orgmapping properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| 1 | 1 | 11 |
| 1  | 1 | 111 |


### mail.properties (/etc/sw300/mail.properties)

The following table shall give an overview about the specific mail properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| MailUtil_from | _No_Reply__@sw360.org | desc |
| MailUtil_host | | desc |
| MailUtil_port | 25 | desc |
| MailUtil_enableStarttls | false | desc |
| MailUtil_enableSsl |false | desc |
| MailUtil_isAuthenticationNecessary | true | desc |
| MailUtil_login | | desc |
| MailUtil_password | | desc |
| MailUtil_enableDebug | false | desc |
| MailUtil_supportMailAddress | http://localhost:5984 | desc |
| subjectKeyInPropertiesFile | datahandlertestdb | desc |
| textKeyInPropertiesFile | | desc |
| defaultBegin |  | desc |
| defaultEnd | | desc |
| unsubscribeNoticeBefore | | desc |
| unsubscribeNoticeAfter | | desc |



### databasetest.properties (/etc/sw300/databasetest.properties)

The following table shall give an overview about the specific databasetest properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| couch_db_url | http://localhost:5984 | desc |
| couch_db_database | datahandlertestdb | desc |
| couchdb.username | | desc |
| couchdb.password | | desc |


