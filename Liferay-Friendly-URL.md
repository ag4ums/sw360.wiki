### Introduction

The normal generated portlet URLs containing a set of internal liferay request parameters. <br>
These long URLs of links or forms are mostly not readable and its not easy to share it somewhere else.

General liferay portlet URL: <br>
```
http://localhost:8080/web/guest/examples?p_p_id=example_WAR_ExamplePortlet&p_p_lifecycle=0&p_p_state=maximized&p_p_mode=view&p_p_col_id=column-1&p_p_col_count=1&_example_WAR_ExamplePortlet_javax.portlet.action=new
```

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
```
<?xml version="1.0"?>
<!DOCTYPE routes PUBLIC "-//Liferay//DTD Friendly URL Routes 6.2.2//EN"
"http://www.liferay.com/dtd/liferay-friendly-url-routes_6_0_0.dtd">
<routes>
	<route>
		<pattern>/action/{actionName}</pattern>
		<generated-parameter name="javax.portlet.action">{actionName}</generated-parameter>
		<ignored-parameter name="p_auth"/>
		<ignored-parameter name="p_p_id"/>
		<implicit-parameter name="p_p_lifecycle">1</implicit-parameter>
		<implicit-parameter name="p_p_state">normal</implicit-parameter>
		<implicit-parameter name="p_p_mode">view</implicit-parameter>
	</route>
</routes>
```

Explanation of the liferay friendly mapper route parameters: <br>
**routes:** routes element which contains all routes entry <br>
**route:** single route element entry  <br>
**pattern:** pattern of the mapped friendly URL (visible in address bar) <br>
**generated-parameter:** These parameters will be generated from parameters in the request URL <br>
**ignored-parameter:** These parameters will be ingored and not included in gnerated URLs <br>
**implicit-parameter:** Used for static attributes which can be ignored by recognition <br>
**overridden-parameter:** Specifies a parameter that should be set to a certain value when a URL is recognized <br>
<br>
It is necessary to order the parameters as described above. <br>
These files should located in the resources folder otherwise tomact can not initialize the XML routes. <br>
<br>
**Configuration of friendly URL Java class** <br>
<br>
_MODIFY liferay-portlet.xml_
<br>
```
<friendly-url-mapper-class>com.liferay.portal.kernel.portlet.DefaultFriendlyURLMapper</friendly-url-mapper-class>
<friendly-url-mapping>example</friendly-url-mapping>
<friendly-url-routes>com/.../example-friendly-url-routes.xml</friendly-url-routes>
```
<br>
In the next step we need one java implemetation class to generated the liferay friendly urls. <br>
Liferay provides the "DefaultFriendlyURLMapper" class to create the urls based on our rules.
<br>
The liferay friendly url mapper configuration is placed after <icon\> and before <instanceable> tag.

### Friendly URL Mapper result

**Liferay will generate the following friendly URL** <br>
```
http://localhost:8080/web/guest/examples/-/example/action/new
```
<br>

1. The liferay framework will add "-" (dash)
1. Friendly URL mapper name which is configured in <friendly-url-mapping> (liferay-portlet.xml) element
1. Pattern name with generated paramaters wich is same as in <pattern> (example-friendly-url-mapper.xml) defined.

### Additional

Friendly URL mapper functionality is not working if the portletURL API is used to generate the liferay URL in local javascript. <br>
It is helpfull to generate <portlet:renderURL> placeholder and replace them by using dummy values.

