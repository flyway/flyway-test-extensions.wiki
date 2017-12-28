## Introduction

With the annotation you get the possibility to reset your database.<br>
See also the source code [FlywayTest](https://github.com/flyway/flyway-test-extensions/blob/master/flyway-test-extensions/flyway-spring-test/src/main/java/org/flywaydb/test/annotation/FlywayTest.java) or a usage example [UsageFlywaySpringTest](https://github.com/flyway/flyway-test-extensions/wiki/Usage-flyway-spring-test).

## Features

 * ***invokeCleanDB***<br>execute flyway command clean.<br> Default value is *true*

 * ***invokeBaselineDB***<br>execute flyway command baseline.<br> Default value is *false*

 * ***invokeMigrateDB***<br> execute flyway command migrate.<br> Default value is *true*

 * ***locationForMigrate*** <br>extend the default directory with the list of directories. 

 * ***overrideLocations*** <br>if it is set to true the content of *locationsForMigrate* will complete replace the search path for migration files. <br>Default value is *false*
