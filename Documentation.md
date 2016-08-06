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


  
