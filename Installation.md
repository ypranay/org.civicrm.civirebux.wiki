**Installation**

CiviREBUX supports all the 3 CiviCRM-supported CMSs - Wordpress, Drupal and Joomla. The following instructions pertain to Wordpress and can be replaced by equivalent versions in Drupal or Joomla:

- Locate the CiviCRM extensions directory. By default, it is set to `[CiviCRM.files]/ext`.

![](https://s31.postimg.org/5x02k9xej/extdir.png)

- Download the repository and place it in the CiviCRM extensions directory.
- For CiviCRM < 4.7
    -   From your CiviCRM dashboard, goto Administer -> System Settings -> Manage Extensions 
- For CiviCRM >= 4.7
    -   From your CiviCRM dashboard, goto Administer -> System Settings -> Extensions 
- Install CiviREBUX (org.civicrm.civirebux) from the list of available extensions.
- CiviREBUX also requires a custom permission - *access CiviCRM Civirebux* , so you will need to apply that to your user role as well.

Finally, this is how it should look like-

![](https://s31.postimg.org/epfly4417/ext.png)

**CiviREBUX was developed and tested on CiviCRM 4.7 only. Please prefer to use CiviCRM 4.7 until it is declared production ready for other versions as well.** 
