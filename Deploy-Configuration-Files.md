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
| key.auth.email | EMAIL | desc |
| key.auth.extid | EXTID | desc |
| key.auth.givenname | GIVENNAME | desc |
| key.auth.surname | SURNAME | desc |
| key.auth.department | DEPARTMENT | desc |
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
| programming.languages | [ "ActionScript", "AppleScript", "Asp","Bash", "BASIC", "C", "C++", "C#", "Cocoa", "Clojure","COBOL","ColdFusion", "D", "Delphi", "Erlang", "Fortran", "Go", "Groovy","Haskell", "JSP", "Java","JavaScript", "Objective-C", "Ocaml","Lisp", "Perl", "PHP", "Python", "Ruby", "SQL", "SVG","Scala","SmallTalk", "Scheme", "Tcl", "XML", "Node.js", "JSON" ] | desc |
| software.platforms | [ "Adobe AIR", "Adobe Flash", "Adobe Shockwave", "Binary Runtime Environment for Wireless", "Cocoa (API)", "Cocoa Touch", "Java (software platform)|Java platform", "Java Platform, Micro Edition", "Java Platform, Standard Edition", "Java Platform, Enterprise Edition", "JavaFX", "JavaFX Mobile", "Microsoft XNA", "Mono (software)|Mono", "Mozilla Prism", ".NET Framework", "Silverlight", "Open Web Platform", "Oracle Database", "Qt (framework)|Qt", "SAP NetWeaver", "Smartface", "Vexi", "Windows Runtime" ] | desc |
| operating.systems | [ "Android", "BSD", "iOS", "Linux", "OS X", "QNX", "Microsoft Windows", "Windows Phone", "IBM z/OS"] | desc |
| clearing.teams | org1,org2,org3 | desc |
| state | [ "Active", "Phase out", "Unknown"] | desc |
| project.type | [ "Customer Project", "Internal Project", "Product", "Service", "Inner Source"] | desc |
| project.externalkeys | internal.id | desc |
| license.identifiers | [] | desc |
| component.categories | [ "framework", "SDK", "big-data", "build-management", "cloud", "content", "database", "graphics", "http", "javaee", "library", "mail", "mobile", "security", "testing", "virtual-machine", "web-framework", "xml"] | desc |
| component.externalkeys | com.github.id,com.gitlab.id,purl.id" | desc |
| custommap.project.roles |Stakeholder,Analyst,Contributor,Accountant,End user,Quality manager,Test manager,Technical writer,Key user | desc |
| custommap.component.roles | Committer,Contributor,Expert | desc |
| custommap.release.roles | Committer,Contributor,Expert | desc |
| custommap.release.externalIds | [] | desc |
| release.externalkeys | org.maven.id,com.github.id,com.gitlab.id,purl.id | desc |
| projectimport.hosts | | desc |
| preferred.country.codes | DE,AT,CH,US | desc |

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
| match.prefix | false | desc |
| enable.custom.mapping | false | desc |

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


