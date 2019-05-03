The sw360REST API provides access to project resources for external clients. It is one subproject of the sw360 distribtuion.

# Project Structure

This project provides a REST API infrastructure for sw360, including:
* OAuth2 Authorisation Server, subproject `authorization-server`, implementing an OAuth workflow.
* REST API Gateway, subproject `resource-server`, providing access to the data.

The Rest API implementation uses
* The `resource-server` thrift backend services for accessing the sw360 data
* The `authorization-server`  uses the Liferay user management to authenticate users.

# API Principles

The REST API provides Hypermedia using [HAL](http://stateless.co/hal_specification.html) (Hypertext Application Language). 
The following examples show some ideas of the REST API. It can be obtained by

```
https://[hostname]:[port]/resource/api/browser/index.html#/resource/api
```
Note that the printout from below is maybe not the actual printout of your version:
```
{
  "_links": {
    "sw360:attachments": {
      "href": "https://dev.sw360.siemens.com/resource/api/attachments{?sha1}",
      "templated": true
    },
    "sw360:components": {
      "href": "https://dev.sw360.siemens.com/resource/api/components"
    },
    "sw360:licenses": {
      "href": "https://dev.sw360.siemens.com/resource/api/licenses"
    },
    "sw360:licenseinfo": {
      "href": "https://dev.sw360.siemens.com/resource/api/licenseinfo"
    },
    "sw360:projects": {
      "href": "https://dev.sw360.siemens.com/resource/api/projects"
    },
    "sw360:releases": {
      "href": "https://dev.sw360.siemens.com/resource/api/releases"
    },
    "sw360:users": {
      "href": "https://dev.sw360.siemens.com/resource/api/users"
    },
    "sw360:vendors": {
      "href": "https://dev.sw360.siemens.com/resource/api/vendors"
    },
    "sw360:vulnerabilities": {
      "href": "https://dev.sw360.siemens.com/resource/api/vulnerabilities"
    },
    "profile": {
      "href": "https://dev.sw360.siemens.com/resource/api/profile"
    },
    "curies": [
      {
        "href": "https://dev.sw360.siemens.com/resource/docs/{rel}.html",
        "name": "sw360",
        "templated": true
      }
    ]
  }
}
```

# API Documentation

SW360 deploys at every instance a REST API documentation. There are the following URLs offered at each instance

| URL | Description |
| --- | --- |
| https://[hostname]:[port]/resource/docs/index.html | Small overview page |
| https://[hostname]:[port]/resource/docs/api-guide.html | The API Description for the currently running server |
| https://[hostname]:[port]/resource/api/browser/index.html#/resource/api | Integrated HAL browser to directly surf the API |

# Usage

Well, for using the REST API there are plenty of client implementations and frameworks available for a varienty of platforms. A basic issue is the authentication which is done in two modes:

* Using the OAuth (legacy) workflow using the authorization-server.
* Using self generated access-keys in the UI.

Why there are two authentication methods? Because the OAuth legacy workflow is implementing the user name and password case, which is the basic authentication method for the SW360, even also when logging in when SW360 is integrated with an LDAP server for external user management. If SW360 is not setup with user names of passwords anymore, then it does not make sense to start it over to allow it for the REST API, as such, a straight forward way of offering access key was also offered.

## OAuth-based Access

There are two steps you need to do with your client. First, Obtain an authorization token. This can be done by executing on the development instance for example be:

```
curl -X POST --user 'trusted-sw360-client:sw360-secret'
  -d 'grant_type=password&username=user@sw360.org&password=12345'
  https://[hostname]:[port]/authorization/oauth/token -k
```

Example response:

```
"access_token":"eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOlsic3czNjAtUkVT
VC1BUEkiXSwidXNlcl9uYW1lIjoidXNlcjFAc3czNjAub3JnIiwic2NvcGUiOlsiYWxsIl0sImV4
cCI6MTUxNTc3MTI4NCwiYXV0aG9yaXRpZXMiOlsiUkVBRCIsIldSSVRFIl0sImp0aSI6ImE
wNGExODE2LTAzOGEtNDM0Mi04NDQ0LTBiM2NiMGExOTVhYiIsImNsaWVudF9pZCI6
InRydXN0ZWQtc3czNjAtY2xpZW50In0.EIc_lhW3uH1uxrMIFdvc5c-zIciAR2aYJzF9ALR5Un7nJ6nbIEY0mk_JcVwE5cLtTUej3pN-v2IHkUi3SG2ZRE3VaFU6M5-WkHAYM69VcHYa6tJmzz4-q8XEWQeIGDEWFaz2T8_ycfhqvL9oORXlf-3367K3SuurJZNCMm4qZco-aUwrTLzpC6ZfenyD1GQbkaDoGtvgx0bwXmOMhhwCeSTfQXvqxLyJIlx-Vp3R_Y2N0PjCeulOlJPfzJl-J7uwu8u4_IhM_dlnSN1tPLZGR3GXK6IGck5FiDGixIbcdml6w0pTY50ae4QUWVFl5r-xJlUl5pWYEdRkBYOMF773dw",
"token_type":"bearer",
"expires_in":3599,
"scope":"all",
"jti":"a04a1816-038a-4342-8444-0b3cb0a195ab"
``` 

Of course, for your instance, the user must be your user credentials and the trusted client secret looks different. Interested in learning what this secret is? It is defined in the `application.yml` of the authorization-server.

Second you need to parameterize your request with this token. An example request can be seen in the documentation of the your deployed system.

More Links:

* OAuth more information: https://oauth.net/2/
* Decode Bearer tokens at: https://jwt.io/

## Self-Generated Access Key

If you do not do logins base don user name and password anymore, then also the access for the REST API will be different. Basically, a user can go into the "Preferences" section of the sw360 application and generate tokens. Tokens are not specifically encoded but act as access key. The UI allows for

* generate an access key with `READ` and `WRITE` permissions
* generate the access key with validation date
* generate a name for the token in order to list issued access key 
* list issued access keys for deletion before invalidation

Then the user can form a request which contains the access key instead of the bearer token which could look as follows:

```
curl 'http://localhost:8080/resource/api/projects' -i -H 'Authorization: Token 1DWsJ3mtxDEKdIvVicom' -H 'Accept: application/hal+json'
```
(note that accessing the REST API using `http` is not excellent practise). ... which yields the following response:
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
X-Content-Type-Options: nosniff
X-XSS-Protection: 1
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
X-Frame-Options: SAMEORIGIN
Content-Type: application/hal+json;charset=UTF-8
Transfer-Encoding: chunked
Date: Fri, 03 May 2019 14:19:53 GMT

{
  "_embedded" : {
    "sw360:projects" : [ {
      "name" : "testing",
      "version" : "",
      "projectType" : "CUSTOMER",
      "visibility" : "EVERYONE",
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/resource/api/projects/68783161b162bc45ee7f1e09101ae50e"
        }
      }
    } ]
  },
  "_links" : {
    "curies" : [ {
      "href" : "http://localhost:8080/resource/docs/{rel}.html",
      "name" : "sw360",
      "templated" : true
    } ]
  }
}
```
# Configuration

The configuration of the REST API has three main areas:

* The `application.yml` in the authorization-server
* The `application.yml` in the resource-server
* The `sw360.properties` for both servers

Please note that all the configuratiuons could be provided centrally in the `/etc/sw360/` directory. As such, the `sw360.properties` sits directly in `/etc/sw360/`. For rest-specific configurations the application considers the solution `/etc/sw360/rest`.

The properties for the `sw360.properties` are:

| Key | Values |
| --- | --- |
| rest.write.access.usergroup | general access restriction: there can be a user group level (`USER|CLEARING_ADMIN|...`) defined require dfor write access at minimum |
| rest.security.client.id | client id for OAuth workflow |
| rest.security.client.secret | client secret for OAuth workflow |
| rest.access.token.validity.seconds | seconds value for valididty of an access token for the OAuth access |
| rest.apitoken.generator.enable | canbe `true`or `false` to actually activate the UI-based access key generation |
| rest.apitoken.read.validity.days | upper limit for validity for generated read access keys in days |
| rest.apitoken.write.validity.days | upper limit for validity for generated write access keys in days |

The values in `sw360.properties` are basically overriding values found in `application.yml`. The *.yml files do also contain basic spring settings. The keys, specifically for sw360 are:

| Key | Values |
| --- | --- |
| thrift-server-url  | URL where the thrift backend services sit, e.g. http://localhost:8080 |
| test-user-id  | Only for developing, simple test user short cut, must be pulled off for productive |
| test-user-passwors | see above  |
| couchdb-url  | URL of the couhdb server, e.g. https://localhost:5984 |
| cors: allowed-origin: | value for cross origin ressource sharing  |

# Tools

To get data and interact with the sw360 REST API the HAL-Browser is recommended. Currently, the HAL-Browser is also deployed on the sw360 development instance, but this is likely to change once the REST API has evolved more. Currently the URL of HAL-Browser is:

```
https://[hostname]:[port]/resource/api/browser/index.html#/resource/api
```
An example for a screenshot is as follows:

![rest-hal-explorer](https://user-images.githubusercontent.com/29916928/39576770-90b2b576-4edf-11e8-9d1b-742c10d88b8e.png)

To obtain a token, here is another example:

```
Auth URL: https://localhost:8443/authorization/oauth/auhtorize
Access Token: https://localhost:8443/authorization/oauth/token?grant_type=password&username=<LIFERAY-USER>&password=<LIFERAY-USER-PW>
ClientID: trusted-sw360-client
ClientSecret: sw360-secret
Scope (optional): all
Grant Type: Client Credentials
```

Please refer to the REST API spring configuration ([application.yml authorization-server](https://github.com/eclipse/sw360/blob/master/rest/authorization-server/src/main/resources/application.yml))
<br>
You have to use the access token as header parameter in your rest request. <br><br>
Please add a new header: <br>
- Key: Authorization <br>
- As value you need to enter: `Bearer [ACCESS_TOKEN]` where `[ACCESS_TOKEN]` actually contains your token. If you are using access keys, there will be the value `Token [ACCESS_Key]`.

#### Example – Get a list of projects

Here is an example how to query for all projects as HTTP GET Request. As for the resource endpoint, the request:
```
https://sw360.org/resource/api/projects (or /resource/api/projects)
```
will return the follwing response:

![rest-explorer2](https://user-images.githubusercontent.com/29916928/39579586-6b1d1736-4ee7-11e8-8faf-da71c8776680.png)

# Known Problems

If you use Nginx or Apache as request front end server there maybe some configuration caveats: The REST API objects provides self links to reference to other objects also including the protocol prefix. These links are realized on Hypertext Application Language (HAL) for example you will find in REST responses:

```  
 "_links": {
    "self": {
     "href": "https://localhost:8443/resource/api/projects/065f3aa45c2683297fd1bb39296f519d"
 }
```

The REST spring boot applications are using the Tomcat environment configuration to generate the HAL links. If the Tomcat is only configured as HTTP, the generated links will contain the `http` protocol and port - which is a problem if the server should be contacted over `https`only. This problem occurs, if tomcat is used together with Nginx, Apache httpd or other Web servers, which are configured to repsond only to `https`.
 
Solution is to set for example in Nginx HTTP 'X-Forward-*' headers on a reverse proxy, for example:

``` 
 location / {
   ...
   proxy_set_header        X-Forwarded-Port   443;
   proxy_set_header        X-Forwarded-Proto  https;
 }
```

For other Web srevers, there might a similar solution.