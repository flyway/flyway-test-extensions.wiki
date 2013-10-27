##Introduction =

With the annotation you get the possibility to reset your database.<br>
See also the source code [FlywayTest](https://github.com/flyway/flyway-test-extensions/blob/master/flyway-test-extensions/flyway-spring-test/src/main/java/com/googlecode/flyway/test/annotation/FlywayTest.java) or a usage example [UsageFlywaySpringTest].

##Features

 * ***invokeCleanDB***<br>execute flyway command clean.<br> Default value is *true*

 * ***invokeInitDB***<br>execute flyway command init.<br> Default value is *true*

 * ***invokeMigrateDB***<br> execute flyway command migrate.<br> Default value is *true*

 * ***locationForMigrate*** <br>extend the default directory with the list of directories. 

 * ***overrideLocations*** <br>if it is set to true the content of *locationsForMigrate* will complete replace the search path for migration files. <br>Default value is *false*

 * ***baseDirsForMigrate***<br>extend the default directory with the list of directories and invoke migrate. ***DEPRECATED***