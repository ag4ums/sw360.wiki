## Introduction

The sw360REST API provides access to project resources for external clients. 

Please note the state of the REST API is experimental and its may exposed by breaking changes.


## Project structure

This project provides a REST API infrastructure for sw360, including
* OAuth2 Authorisation Server (subproject authorization-server)
* REST API Gateway (subproject resource-server)


## API Principles
The REST API provides Hypermedia using [HAL](http://stateless.co/hal_specification.html) (Hypertext Application Language). <br>
The following examples show some ideas of the REST API.
As mentioned above, this is NOT the final API,
it is just a base for discussion.


```
 API root (index):
 [source, json]
 {
   "_links" : {
     "sw360:attachments" : {
       "href" : "http://localhost:8080/api/attachments{?sha1}",
       "templated" : true
     },
     "sw360:components" : {
       "href" : "http://localhost:8080/api/components"
     },
     "sw360:projects" : {
       "href" : "http://localhost:8080/api/projects"
     },
     "sw360:releases" : {
       "href" : "http://localhost:8080/api/releases"
     },
     "sw360:users" : {
       "href" : "http://localhost:8080/api/users"
     },
     "profile" : {
       "href" : "http://localhost:8080/api/profile"
     },
     "curies" : [ {
       "href" : "http://localhost:8080/docs/html5/{rel}.html",
       "name" : "sw360",
       "templated" : true
     } ]
   }
 }
```

## How to use it

**Current endpoints:** <br>
Actually the rest API uses the following application context paths:
<br><br>
(Authorization-Server)<br>
https://localhost:8443/authorization/oauth/authorize<br>
https://localhost:8443/authorization/oauth/check_token<br>
https://localhost:8443/authorization/oauth/token<br>
alternative http://localhost:8080/authorization/oauth/token<br>
<br><br>
(Resource-Server)<br>
https://localhost:8443/resource/api/licenses<br>
https://localhost:8443/resource/api/projects<br>
https://localhost:8443/resource/api/components<br>
....<br>
alternative http://localhost:8080/resource/api/licenses<br>
<br><br>
**Generate Access Token:**<br><br>
You can generate the oauth2 access token by calling the following endpoint address.<br>
It is necessary to use the HTTP basic authentication and the Liferay credentials for the grant type:<br>
```
e.g. (http):
curl -X POST --user 'trusted-sw360-client:sw360-secret' -d 'grant_type=password&username=<LIFERAY-USER-LOGIN>&password=<LIFERAY-USER-PASSWORD>' http://localhost:8080/authorization/oauth/token
   Response: {"access_token":"eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOlsic3czNjAtUkVTVC1BUEkiXSwidXNlcl9uYW1lIjoiYWRtaW5Ac3czNjAub3JnIiwic2NvcGUiOlsic3czNjAucmVhZCIsInN3MzYwLndyaXRlIl0sImV4cCI6MTUxMTgxNDUyNSwiYXV0aG9yaXRpZXMiOlsiUk9MRV9TVzM2MF9VU0VSIl0sImp0aSI6IjcyYWIxOGRlLWQ1NmQtNDM2OS1iNmFlLWEwYWViZDE1MDg0NiIsImNsaWVudF9pZCI6InRydXN0ZWQtc3czNjAtY2xpZW50In0.e3biYixvg8UZrLVxP4ts_jNemyaCkdVq9s0d1NCExrSN_UaX0wX085RUJqLL43aRi8ZelsgUjSqp0eR9ev5jObFZ5nRqRRwnTBpi9RmGfOxxav9Vjq8DOLAf7sQzIR2CFFtBIcC-WLGwKYcQoUrk6zyux7BxgdxdLp4WNx_ERz0Nx1uazrz4UieIRKXZ474AKAXbx9Q5gwC-uYSx6HHcePHV7TTeFCQYEN7zG9yCJsabr6nZSaflNVw8KE2Ot0nMiUF6QDRST4Nh6-aLFAHkV59dKOXjTdeZC760RpdSXbm_0XLL9aFTtdgEMiZc2B2iSFjY-XcMJJqmYlesLKVMBw","token_type":"bearer","expires_in":3599,"scope":"all","jti":"72ab18de-d56d-4369-b6ae-a0aebd150846"}
```
```
e.g. (https):
curl -X POST --user 'trusted-sw360-client:sw360-secret' -d 'grant_type=password&username=<LIFERAY-USER-LOGIN>&password=<LIFERAY-USER-PASSWORD>' https://localhost:8443/authorization/oauth/token
   Response: {"access_token":"eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOlsic3czNjAtUkVTVC1BUEkiXSwidXNlcl9uYW1lIjoiYWRtaW5Ac3czNjAub3JnIiwic2NvcGUiOlsic3czNjAucmVhZCIsInN3MzYwLndyaXRlIl0sImV4cCI6MTUxMTgxNDUyNSwiYXV0aG9yaXRpZXMiOlsiUk9MRV9TVzM2MF9VU0VSIl0sImp0aSI6IjcyYWIxOGRlLWQ1NmQtNDM2OS1iNmFlLWEwYWViZDE1MDg0NiIsImNsaWVudF9pZCI6InRydXN0ZWQtc3czNjAtY2xpZW50In0.e3biYixvg8UZrLVxP4ts_jNemyaCkdVq9s0d1NCExrSN_UaX0wX085RUJqLL43aRi8ZelsgUjSqp0eR9ev5jObFZ5nRqRRwnTBpi9RmGfOxxav9Vjq8DOLAf7sQzIR2CFFtBIcC-WLGwKYcQoUrk6zyux7BxgdxdLp4WNx_ERz0Nx1uazrz4UieIRKXZ474AKAXbx9Q5gwC-uYSx6HHcePHV7TTeFCQYEN7zG9yCJsabr6nZSaflNVw8KE2Ot0nMiUF6QDRST4Nh6-aLFAHkV59dKOXjTdeZC760RpdSXbm_0XLL9aFTtdgEMiZc2B2iSFjY-XcMJJqmYlesLKVMBw","token_type":"bearer","expires_in":3599,"scope":"all","jti":"72ab18de-d56d-4369-b6ae-a0aebd150846"}
```

**Rest addon/plugin:** <br>
The HAL-Browser is not a part of this pull request.
But beside the HAL-Browser you can use several plugins/addons for Firefox or chrome.
I recommend the postman addon (chrome).
In postman you can directly authorize with oauth 2.0 to generate an access token.

![postman1](https://user-images.githubusercontent.com/29916928/33284867-c137815e-d3b0-11e7-9c43-563412608f3f.png)

**Authorization settings:**

```
Auth URL: https://localhost:8443/authorization/oauth/auhtorize
Access Token: https://localhost:8443/authorization/oauth/token?grant_type=password&username=<LIFERAY-USER>&password=<LIFERAY-USER-PW>
ClientID: trusted-sw360-client
ClientSecret: sw360-secret
Scope (optional): all
Grant Type: Client Credentials
```


![postman2](https://user-images.githubusercontent.com/29916928/33284951-10495632-d3b1-11e7-82a8-0ee99b77243c.png)


You can also use the access token as header parameter in your rest request.
Please add a new header:
- Key: Authorization
- Value: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdWQiOlsic3czNjAtUkVTVC1BUEkiXSwidXNlcl9uYW1lIjoiYWRtaW5Ac3czNjAub3JnIiwic2NvcGUiOlsic3czNjAucmVhZCIsInN3MzYwLndyaXRlIl0sImV4cCI6MTUxMTgxMTU1NSwiYXV0aG9yaXRpZXMiOlsiUk9MRV9TVzM2MF9VU0VSIl0sImp0aSI6IjI4ZWI0ZTE0LTkzZGYtNDYxZC1iZjhhLTIwYjQ1OGQxOTc1OCIsImNsaWVudF9pZCI6InRydXN0ZWQtc3czNjAtY2xpZW50In0.Cbaqzyq6Yr7oM4Me0SSmeSbjypDZwHwOuJiVlZ4Ee98cdvyhCr7dI3ZV9-zKaiwrcnB9ERdJuoHcTOr1yMK8yvVlRMxwlkSE0QQvIyYUP0KIvR3ZuSTn25rl5inhBzy9usibJ9aQB4MMZOyhvoajuRWL09h0_Dx_gxjJDBMa8MNiNjXzIiF9s5YZbFPGlTaRWoXrTOZAvoUnJXlI_e6q9aMemLa7YGtSERte52LopAfRMpAmgiAJJD_NBijDFyozzhG2wlw6Xdk-B7wEfE7n2TjIhr05KXHYQcNeDhxScFGw_p9jInfm7-gy1q2rmoH_zlMcNedofGvz7uMewvLdew

**As value you need to enter: "Bearer " + ACCESS_TOKEN**

![postman3](https://user-images.githubusercontent.com/29916928/33285060-740b2074-d3b1-11e7-9a22-d8babde7dd3d.png)

## Known Problems
- Nginx and Apache Configuration
Please consider the following configuration if you are using Nginx/Apache.
The REST API objects provides self links to reference to other objects.
These links are realized on Hypertext Application Language (HAL).
 
e.g. 
 
       "_links": {
          "self": {
            "href": "https://localhost:8443/resource/api/projects/065f3aa45c2683297fd1bb39296f519d"
          }
 
The REST spring boot applications are using the Tomcat environment configuration to generate the HAL links.
If the Tomcat is only configured as HTTP, the generated links will contain the HTTP protocol and port.
This will cause some problems if tomcat is used together with Nginx which is configured as HTTPS.
 
Setting Nginx HTTP 'X-Forward-*' headers on a reverse proxy
 
location / {
  ...
  proxy_set_header        X-Forwarded-Port   443;
  proxy_set_header        X-Forwarded-Proto  https;
}