## Introduction 

With the annotation you get the possibility to use some basic [DBUnit](http://www.dbunit.org/) features. 
 * insert of table content
 * store table content to XML files

See also the source code [DBUnitSupport.java](https://github.com/flyway/flyway-test-extensions/blob/master/flyway-test-extensions/flyway-dbunit-test/src/main/java/com/googlecode/flyway/test/dbunit/DBUnitSupport.java)

## Features 

 * ***saveFileAfterRun***<br>specifiy the location of the export file. If the value is empty no table export can be done.<br>Should be used together with `saveTableAfterRun`.<br> Default value is *empty string*

 * ***saveTableAfterRun***<br>Specify the tablename and the corresponding SQL select statement to store the result table result.<br> Default value is *a empty list*

 * ***loadFileForRun***<br>Use a DBUnit command and a specifiy XML DBUnit file together.<br>For one file you must specify two entries one for the command and one for the locatioon of the file.<br>Example: "INSERT","mydir/mytestinserts.xml"<br> Default value is *a empty list*