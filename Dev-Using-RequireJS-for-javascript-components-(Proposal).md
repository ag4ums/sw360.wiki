# Status quo
Today most of the javascript code runs in the global namespace. This increases the risk of overwriting symbols in the global namespace due to different libraries and snippets.

# Proposal
We should use RequireJS (http://requirejs.org/) to modularize our code and to have clear namespaces for each component. In addition some of the code may be reused more easily. Other advantages:
- libraries like jquery or datatables can be imported by name but without a specified version
- if necessary, specific versions can be imported for parts of the page
- it is very easy to only load needed dependencies
- good support of webjars due to webjars-locator. Webjars a are automatically accessible through RequireJS.

# How to use - example
There is a new jspf-file to be included in jsps to enable RequireJS support:

    <%@ include file="/html/utils/includes/requirejs.jspf" %>

When RequireJS is enabled with the above include, all libraries can be accessed and code can be scoped:

    require(['jquery', 'component/searchfield', 'component/confirm', /* jquery-plugins: */ 'datatables', 'jquery-ui'], function($, searchfield, confirm) {
        // code goes here, libraries can be used through the variables $, searchfield and confirm
        // Note: jquery-plugins does not have to be bound to variables since they directly register themselves in the jquery object
    });

# Migration
## Migrate a JSP
To migrate a JSP to use RequireJS the following steps have to be done:

1. Enable RequireJS support by including `requirejs.jspf`
1. Enclose the existing code in a `require`-function (**Attention:** Also read "Co-existence with AUI().use()" below)
1. Remove existing `script`-tags that loads the javascript files "manually"
1. Rewrite code that access functions inside the new `require`-function from outside (e.g. click handlers, see below)

## Co-existence with AUI().use()
If you need to use AUI().use() in your code, e.g. to grab the PortletURL object, you have to call this function first and call `require` inside. Otherwise the code may not be executed correclty if the 'Drag&Drop' error occurs to early during page loading:

    AUI().use('liferay-portlet-url', function () {
        require(['jquery', 'component/searchfield') {
            // AUI and require modules loaded and available
        });
    });

## Migrate click-handlers
Since none of the defined functions remains in the global scope click handlers defined in the attributes of a tag would no longer work. Use jQuery to attach a click handler instead:

    $('#exportSpreadsheetButton').on('click.components', exportSpreadsheet)

This click handler is added inside the RequireJS-scope where the function `exportSpreadsheet` is defined.
You may also attach handler for distinct elements in each row of a table:

    $('#componentsTable').on('click.components', 'img.delete', function(event) {
         // do stuff
    });

## Make a component out of a javascript file or function
There are several javascript files and functions below `/html/js'. They can be make compatible to RequireJS as follows:

1. Create a new file inside `/html/js/component` with a proper name that describes the functionality for the new component
1. Define the component and point to the legacy function, e.g.

        define('component/confirm', ['jquery', /* jquery-plugins: */ 'jquery-confirm'], function($) {
            return {
                confirmDeletion: deleteConfirmed /* pointer to legacy method in main.js */
            };
        });

1. Afterwards the component can be loaded using the name `component/confirm`, e.g.

        require(['component/confirm'], function(confirm) {
            confirm.confirmDeletion(/*...*/);
        });

**Note** The legacy function should be moved inside the component as soon as the function is no longer accessed directly but via RequireJS only.



 