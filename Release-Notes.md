## Unreleased Version 

## Flyway-Test-Extensions 2.2.1 (2013-09.12) 

* Changes *
 * issue 16 avoid leaking database connection in DbUnit part. (Thanks Avaz) 
 * issue 18: change depenedency to new Flyway version 2.2.1

## Flyway-Test-Extensions 2.2 (2013-07-19) 

* Incompatible Changes *
 * See original incompatible changes from [Flyway Release Notes](http://flywaydb.org/documentation/releaseNotes.html)  
 * First database script must start with a different version than 1.0. see Flyway changes.
 * The deprecated {{{flyway.baseDir}}} property has been removed.

* Changes *
 * Use flyway dependency 2.2.
 * issue 13 entries of flyway.properties will be laoded as last inside the property resolver 
 * issue 14 all variables from flyway.properties will be loaded correct into flyway. It can only be solved with flywayContainerContext.xml or flywayPropertiesContext.xml
 * issue 15 support a set off single application context that can be used in project setup. see also [provided application context](Provided-Spring-Application-Context).

## Flyway-Test-Extensions 2.0.3 (2013-01-12) 

* Changes *
 * issue:11 FlywayTest depends on Flyway version 2.0.3
 * enhancement: using a split module container pom into parent pom with dependencies and a moule container pom.
 
## Flyway-Test-Extensions 1.7.0 (2012-10-04) 

* Changes *
 * issue:5 FlywayTest annotation default do not overwrite locations. instead it will be extended.
 * issue:6 flyway-test-extentsions depends on Flyway version 1.7
 * issue:7 flyway-dbunit-test support now customized DatabaseConnectionFactory 
 * issue:9 baseDirMigration are marked as deprecated
 * issue:8, issue:10 FlywayTest annotation use new FlyWay location properties
 

## Flyway-Test-Extensions 1.6.1 (2012-07-12) 

* Changes *
 * issue:4 change Flyway dependency to version 1.6.1
 * issue:3 Flyway Java migration wont be exececuted with annotation FlywayTest
 * issue:1 pom correction for maven-gcu-plugin 

<p>  
</p>
## Flyway-Test-Extensions 1.5 (2012-01-29) 

Initiale release with support for annotations
 * [FlywayTest](./Usage-of-Annortation-FlywayTest)
 * [DBUnitSupport](./Usage-of-Annotation-DBUnitSupport)