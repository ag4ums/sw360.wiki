### Introduction

This wiki page shows all sw360 configurable property keys!


List of all applicable property files in sw360:
- sw360.properties
- fossology.properties
- couchdb.properties
- search.properties
- orgmapping.properties
- databasetest.properties


### sw360.properties (/etc/sw360/sw360.properties)

The following table shall give an overview about the general sw360 configuration settings.

| Property Key | Default|
|:-----------|:------------|
| key.auth.email | EMAIL |
| key.auth.extid | EXTID |
| key.auth.givenname | GIVENNAME |
| key.auth.surname | SURNAME |
| key.auth.department | DEPARTMENT |
| backend.url | http://127.0.0.1:8080 |
| cvesearch.vendor.threshold | 1 |
| cvesearch.product.threshold | 0 | 
| cvesearch.cutoff | 6 |
| combined.cli.parser.external.id.correlation.key | - |
| schedule.cvesearch.firstOffset.seconds | 0 |
| schedule.cvesearch.interval.seconds | "(24*60*60)" |
| autostart | - |
| rest.write.access.usergroup | SW360_ADMIN |
| rest.access.token.validity.seconds | 3600 |
| rest.security.client.id | sw360-trusted-client |
| rest.security.client.secret | sw360-secret |
| programming.languages | ActionScript,AppleScript, Asp,Bash,BASIC, C,C++,C#,Cocoa,Clojure, COBOL,ColdFusion,D, Delphi,Erlang,Fortran, Go,Groovy,Haskell, JSP,Java,JavaScript,Objective-C, Ocaml,Lisp,Perl, PHP,Python,Ruby,SQL ,SVG,Scala,SmallTalk Scheme,Tcl,XML, Node.js,JSON |
| software.platforms | Adobe AIR,Adobe Flash, Adobe Shockwave,Binary Runtime Environment for Wireless,Cocoa (API),Cocoa Touch,Java (software platform)|
| operating.systems | Android,BSD,iOS, Linux,OS X,QNX, Microsoft Windows,Windows Phone,IBM z/OS |
| clearing.teams | org1,org2,org3 |
| state | Active,Phase out,Unknown |
| project.type | Customer Project,Internal Project,Product,Service,Inner Source |
| project.externalkeys | internal.id |
| license.identifiers | - |
| component.categories | framework,SDK,big-data, build-management,cloud,content, database,graphics,http, javaee,library,mail,mobile, security,testing,virtual-machine, web-framework,xml |
| component.externalkeys | com.github.id,com.gitlab.id,purl.id | desc |
| custommap.project.roles |Stakeholder,Analyst,Contributor,Accountant,End user,Quality manager,Test manager,Technical writer,Key user |
| custommap.component.roles | Committer,Contributor,Expert |
| custommap.release.roles | Committer,Contributor,Expert |
| custommap.release.externalIds | - |
| release.externalkeys | org.maven.id,com.github.id,com.gitlab.id,purl.id |
| projectimport.hosts | - |
| preferred.country.codes | DE,AT,CH,US |
| MailUtil_from | _No_Reply__@sw360.org |
| MailUtil_host | - |
| MailUtil_port | 25 |
| MailUtil_enableStarttls | false |
| MailUtil_enableSsl |false |
| MailUtil_isAuthenticationNecessary | true |
| MailUtil_login | - |
| MailUtil_password | - |
| MailUtil_enableDebug | false |
| MailUtil_supportMailAddress | - |
| defaultBegin | - |
| defaultEnd | - |
| unsubscribeNoticeBefore | - |
| unsubscribeNoticeAfter | - |


### fossology.properties (/etc/sw360/fossology.properties)

These configuration parameters are necessary to connect to a fossology server.

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| fossology.host | localhost | desc |
| fossology.port | 22 | desc |
| fossology.user | sw360 | desc |
| fossology.key.file | /fossology.id_rsa | desc |
| fossology.key.pub.file | [fossology.key.file] + .pub | desc |



### couchdb.properties (/etc/sw360/couchdb.properties)

CouchDB and Lucene serach configuration properties.

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| couchdb.url | http://localhost:5984 | desc |
| couchdb.database | sw360db | desc |
| couchdb.user | - | desc |
| couchdb.password | - | desc |
| couchdb.userdb | sw360users | desc |
| couchdb.attachments | sw360attachments | desc |
| couchdb.fossologyKeys | sw360fossologyKeys | desc |
| couchdb.vulnerability_management | sw360vm | desc |
| lucenesearch.limit | 25 | desc |
| lucenesearch.leading.wildcard* | false | desc |

> \* If you enable lucene leading wildcards you have to enable this configuration also in couchdb-lucene.ini! Leading wildcard search is disabled as default because its a expensive operation. _(couchdb-lucene.ini is part of the couchdb-lucene .war package)_ <br>
> [lucene] <br>
> allowLeadingWildcard=true


### search.properties (/etc/sw360/search.properties)

The following table shall give an overview about the specific search properties

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| search.name.max.length | 64 | desc |



### orgmapping.properties (/etc/sw360/orgmapping.properties)

This configuration file is used to activate the sw360 orgmapping feature.

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| match.prefix | false | desc |
| enable.custom.mapping | false | desc |


### databasetest.properties (/etc/sw360/databasetest.properties)

Just for couchdb database test purpose.

| Property Key | Default| Description |
|:-----------|:------------|:------------|
| couch_db_url | http://localhost:5984 | desc |
| couch_db_database | datahandlertestdb | desc |
| couchdb.username | - | desc |
| couchdb.password | - | desc |