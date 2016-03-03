For the filters that are shown for components and listings, there are some options:

1. The **Keyword search** works directly on the table shown on the main right area. For example in the components portlet, this is in componentsview.jsp. 

2. The **filters** actually result in a new search request, when hitting apply filters button. The project portlet reads the fields and creates a map. Then, the method `refineSearch()` is called from `ProjectPortlet.java`. This method takes the map and the user object and calling the search service (via `ProjectHandler`). The search service has a JavaScript function defined for this particular filter in `ProjectSearchHandler.java`. This is called with the `LuceneAwareDatabaseConnector.java`...

3. Then for each release table, there is a search field in the upper left. This again works on the data of the Release summary object and then filters what is on the client (web browser).