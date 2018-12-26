## How Liquibase Works
* In the Liquibase world, a change is called a changeSet.
* Each changeSet tag is uniquely identified by the combination of the “id” tag, the “author” tag and the changelog file classpath.
* Liquibase executes the databaseChangeLog, which is an XML file where changeSet files are listed. It reads the changeSets in the same order these changes are mentioned in the changelog.
* Liquibase checks the databaseChangeLog table to see if the combination of id/author/filepath has been run.
* Liquibase will insert a new row with the id/author/filepath along with an md5sum of the changeSet in the databaseChangeLog table.
* Liquibase checks if a file was executed or not by using its md5sum hash. Executed changes should not be touched, as this can mess up the schema version and tracking changes. To make a change in the database, always create a new changeSet. If an old executing file is changed, then the tool will fail to run.
## Liquibase offers a rollback feature. 
* This gives you the control to roll back certain changes. For example:
* You can tag your current state of changes with a unique id (e.g. last released project version), execute your new changes and then call a rollback to the created tag.
* You can rollback to a specific date.
* You can rollback the last x number of executed changes.
## How to use
* Add a changeSet in `..cbs\cinema-booking-system\cbs-server\src\main\resources\liquibase\changelog` . You can use pure SQL or Liquibase’s own DSL.
* Include the changeSet in Liquibase master (this is the main file used by Liquibase as the ChangeLog, which should point to your changeSets files) which is located `..cbs\cinema-booking-system\cbs-server\src\main\resources\liquibase\master.xml` .
