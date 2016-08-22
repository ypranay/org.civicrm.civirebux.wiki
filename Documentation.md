**Documentation**

This page talks about the design and implementation of CiviREBUX in detail.

`CRM/Civirebux` is a directory which contains the PHP code that drives the back-end of CiviREBUX.

`CRM/Civirebux/BAO` contains a file `Report.php` which contains functions that are triggered by the Ajax calls made from the front-end. In other words, these functions relay data objects between the database and front-end. Let me briefly talk about the file `Report.php` in detail now.

------------------
`function CRM_Civirebux_BAO_Report::save()` 

Handles the ajax call when the report template is to be saved or overwritten, triggered by on-click event of the button id 'save'. Following values are passed in the 'data' param of the ajax call - 

* **rows** - a list of row attributes in the report template, concatenated by a special symbol '#' into a string  
* **cols** - a list of column attributes in the report template, concatenated by a special symbol '#' into a string
* **renderer** - name of the renderer
* **aggregator** - name of the aggregator
* **vals** - vals field of the report configuration
* **name** - name of the report
* **time** - time of creation/overwriting
* **oldId** - 0 for saving new report, else 'id' of the report which is to be overwritten to
* **desc** - a short description of the report
* **type** - either of 'Contribution' or 'Membership'

If a new report is to be saved, 'oldId' is set to be 0 and all the params above (except the oldId) are written into a database table by the name 'civicrm_civirebux_configuration' as a record, and the id of the inserted record is returned back as a JSON object to the front-end.

If a loaded report is to be overwritten to, 'oldId' is set to be the 'id' of this loaded report and the record pertaining to this 'id' is updated in the same database table. In this case, this very 'id' is returned to the front-end. This is how the 'time' field contains the last time that report was modified (or saved for the first time).

------------------------------------
`function CRM_Civirebux_BAO_Report::loadAll()`

Handles the ajax call when the user clicks the 'Load' button and a dialog box appears with a select box which is to be populated with a list of all the saved reports. 

This function returns only the reports which correspond to the type of the report which is the user is drafting at that moment. So if the user is currently active on a 'Contribution' report, he/she will see a list of only 'Contribution' type reports to choose from, similarly for 'Membership'. This is taken care of by passing the type of the report in the 'data' param of the ajax call and then filtering the records from the database by using an appropriate SQL query.

This function returns a JSON-encoded array of arrays containing all the report configurations from the database.

------------------------------------
`function CRM_Civirebux_BAO_Report::getDataForSavedReport()`

Handles the ajax call when the user clicks the 'View Saved Reports' button and a jQuery datatable is to be populated with a list of all the saved reports, with the columns corresponding to 'id','name','desc',type','time' fields of each report configuration.

Unlike `loadAll()`, this function gives the user freedom to choose from while loading report templates by providing a list of all the report templates from the database. The only difference being that only the above mentioned columns are fetched from the database and stored in a array (default indexing). 

This function returns a JSON-encoded array of arrays containing all the report configurations from the database.

----------------------------------
`function CRM_Civirebux_BAO_Report::load()`

Handles the ajax call when the user clicks the 'Load' button and selects a particular report to be loaded from the dialog box that appears. 

This function fetches a record from the database with 'id' same as the one passed on to this function in the 'data' param of the ajax call and returns it as a JSON-encoded object.

---------------------------------
`function CRM_Civirebux_BAO_Report::addToNavigation()`

This function by default also saves the report configuration into the database, apart from just adding it to the navigation menu. This function receives the same set of fields from the front-end as the `save()` function, except the 'oldId', which has clearly no use in this function. This function first inserts a record corresponding to this configuration into the database and notes the 'id' of the newly added record.

Now, we get the navigation id of the 'CiviREBUX' navitem by using the function `CRM_Core_DAO::getFieldValue()`. This will act as the parent_id when we add a new navitem for this newly added report. While writing the params for this new navitem, we set the 'url' to 'civicrm/civirebux/id' where id is the id of the newly added record in the database, as obtained above. The idea here is that this report should be accessible by passing this url to the browser when the navitem is clicked. 

Once the navitem is added, the page is refreshed from the front-end for the changes in the navigation menu to settle in.

This function returns the name and id of the newly added report, for giving a custom alert to the user when the report has been successfully added to navigation.

-----------------------------------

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

----------------------------------------


***Most of the Commits in the master branch are self-explanatory. Kindly reach out to me in case any explanation is necessary.***
