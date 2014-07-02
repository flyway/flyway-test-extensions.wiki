# DatabaseConnectionFactory

This interface must be implemented if the [DefaultDatabaseConnectionFactory](https://github.com/flyway/flyway-test-extensions/tree/master/flyway-test-extensions/flyway-dbunit-test/src/main/java/com/googlecode/flyway/test/dbunit/DefaultDatabaseConnectionFactory.java) fit not for own uses. 

This implementation must be part of the application context that are used inside the ContextConfiguration.

A example can be found 

 * a [example application context] (https://github.com/flyway/flyway-test-extensions/blob/master/flyway-test-extensions/flyway-test-samples/flyway-test-dbunit-samples/flyway-test-sample-dbunit/src/test/resources/context/dbunit_connection_applicationContext.xml)
 * a example implementation of connection factory [TestDatabaseConnectionFactory](https://github.com/flyway/flyway-test-extensions/blob/master/flyway-test-extensions/flyway-test-samples/flyway-test-dbunit-samples/flyway-test-sample-dbunit/src/test/java/org/flywaydb/test/sample/spring3/TestDatabaseConnectionFactory.java) 
 * usage inside a test case [Spring3DBunitConnectionFactoryTest](https://github.com/flyway/flyway-test-extensions/blob/master/flyway-test-extensions/flyway-test-samples/flyway-test-dbunit-samples/flyway-test-sample-dbunit/src/test/java/org/flywaydb/test/sample/spring3/SpringDBunitConnectionFactoryTest.java)