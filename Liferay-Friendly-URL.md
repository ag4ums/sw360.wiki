### Introduction

The normal generated portlet URLs containing a set of internal liferay request parameters. <br>
These long URLs of links or forms are mostly not readable and its not easy to share it somewhere else.

General liferay portlet URL: <br>
`http://localhost:8080/web/guest/home?p_p_id=example_WAR_ExamplePortlet&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&p_p_col_id=column-1&p_p_col_count=1`

Explanation of the liferay request parameters: <br>
**p_p_id:** The portlet ID (example_WAR_ExamplePortlet)<br>
**p_p_state:** Liferay windows pages state - 1 (normal) 2 (maximize) 3 (minimize) <br>
**p_p_mode**: Mode of the portlet loke like - view edit help <br>
**p_p_lifecycle:** this is life cycle of portlet  0 (render) 1 (action) 2 (server) <br>
**p_p_col_id:** The reference ID of the column in liferay template <br>
**p_p_col_pos:** Specifiy the column position if the the layout having more than one columns. <br>
**p_p_col_count:** ...

### Friendly URL Mapper

Liferay provides a mechanism to shorten the generated urls by using the Friendly URL mapper feature. <br>
How to configure the friendly URL Mapper in Liferay? <br> <br>
**Configuration of URL routes in XML files** <br>
_CREATE example-friendly-url-router.xml_ <br>
`<?xml version="1.0"?>`<br>
`<!DOCTYPE routes PUBLIC "-//Liferay//DTD Friendly URL Routes 6.2.2//EN" "http://www.liferay.com/dtd/liferay-friendly-url-routes_6_0_0.dtd">`<br>
`<routes>`<br>
`<route>`<br>
`<pattern>/action/{actionName}</pattern>`<br>
`<generated-parameter name="javax.portlet.action">{actionName}</generated-parameter>`<br>
`<ignored-parameter name="p_auth"/>`<br>
`<ignored-parameter name="p_p_id"/>`<br>
`<implicit-parameter name="p_p_lifecycle">1</implicit-parameter>` <br>
`<implicit-parameter name="p_p_state">normal</implicit-parameter>` <br>
`<implicit-parameter name="p_p_mode">view</implicit-parameter>` <br>
`</route>` <br>
`</routes>` <br>

Explanation of the liferay friendly mapper route parameters: <br>
**routes:** routes element which contains all routes entry <br>
**route:** single route element entry  <br>
**pattern:**     <br>
**generated-parameter:**    <br>
**ignored-parameter:**     <br>
**implicit-parameter:**     <br>
**overridden-parameter:**    <br>
<br>
It is necessary to order the the parameters as described above.
... tomcat resource files...
<br>
**Configuration of friendly URL Java class**
In the next step we need one java implemetation class to generated the liferay friendly urls.
Liferay provides the "DefaultFriendlyURLMapper" class to create the urls based on our rules.
<br>
_MODIFY liferay-portlet.xml_
<br>
<br>
`<friendly-url-mapper-class>com.liferay.portal.kernel.portlet.DefaultFriendlyURLMapper</friendly-url-mapper-class>` <br>
`<friendly-url-mapping>example</friendly-url-mapping>` <br>
`<friendly-url-routes>com/.../example-friendly-url-routes.xml</friendly-url-routes>` <br>
<br>
The liferay friendly url mapper configuration is placed after <icon\> and before <instanceable> tag.







Weiteres:
friendly url mapper funktioniert nicht auf lokal js (helpfull workaroud to generate placeholder <porlet:renderURL>)


