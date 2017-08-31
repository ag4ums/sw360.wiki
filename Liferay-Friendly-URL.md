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
**p_p_col_pos:** Parameter to specifiy the column position if the the layout having more than one columns. <br>
**p_p_col_count:** ...