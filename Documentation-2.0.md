**Documentation 2.0**

`CRM/Civirebux/Page/Report.php` is the runner PHP script for CiviREBUX which is called when the extension is accessed.

`function CRM_Civirebux_Page_Report::run()`

This function gets the current URL of the page and checks if it has a trailing integer in the URL, meaning a particular report is to be accessed, and not the extension home page. 

* Suppose that is the case and there is a trailing integer in the URL. Now, two cases might arise. 

  -  When the form "whichDataType" was not submitted
 
     This is the case when a report is to be loaded from the list of saved tables or from the navigation menu. In this case, we fetch the configuration corresponding to this 'id' from the database and assign it to a var 'report_config', which will be loaded from the front-end. Also, if this configuration has a 'Contribution' type, we populate the front-end pivot table with 'Contribution' attributes, otherwise 'Membership'. And this type is also assigned as the selected value of the form 'whichDataType'. Finally, `parent::run()` is called.

  -  When the form 'whichDataType' was submitted

     This is the case when the user wanted to change the type of the report and wanted to load a new report, when the page was loaded with a particular report template (had a trailing integer in the URL). Such a use-case can arise when the user clicks on "Go" button while being active on a particular loaded report which might have been loaded by either the navigation menu or by clicking on one of the rows of the datatable. In this case, a new report template must be loaded with type as the one submitted via the form 'whichDataType' and the same should be reflected as the selected value of the dropdown. This is handled properly in the `else` part inside the first `if` condition.

* Coming to the case when there is no trailing integer in the URL. This is a simpler case where clearly a new report is to be loaded. We simply get the value submitted via the form 'whichDataType' and load a new report corresponding to this type. Finally, `parent::run()` is called.

---------------------------------------
`CRM/Civirebux/Data.php` contains the class `CRM_Civirebux_Data` which contains functions viz. `CRM_Civirebux_Data::getContributionData()` and `CRM_Civirebux_Data::getMembershipData()` which finally return formatted Contribution and Membership data, along with proper attributes (for pivot table) using the CiviCRM v3 APIs. There are specialized methods for cleaning and refactoring data obtained from these APIs within `CRM_Civirebux_Data` class as well.

---------------------------------------
`CRM/Civirebux/Upgrader.php` contains the PHP code which runs when the extension is installed/upgraded/enabled/disabled. The function `CRM_Civirebux_Upgrader::install()` internally calls `CRM_Civirebux_Upgrader::upgrade_()` which adds a navitem corresponding to CiviREBUX under Reports and also sets up a database table `civicrm_civirebux_configuration` having the same fields as discussed in [Documentation 1.0] (https://github.com/ypranay/org.civicrm.civirebux/wiki/Documentation)

---------------------------------------
`js/pivottable` contains minified c3.js, d3.js, pivot.js, jquery-ui-1.9.2.js files apart from the `export_renderers.js` file which contains the JavaScript for exporting the pivot data into TSV and CSV formats. After getting the pivot table data into a concatenated string format (separated by newline and '\t' or ',' characters), the latter is outputted into a TSV/CSV file having the following name: **CiviREBUX_Report(TSV/CSV)_YYYYMMDD_HHMM.(tsv/csv)**

---------------------------------------
`xml/Menu/civirebux.xml` file contains the routes (URLs mapping to controllers). There is an item for every CRM-style URL containing the targeted className and functionName linked to that URL.
