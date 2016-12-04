
## Launching all tests

Tests are launched with each gradle build, which may be comprised in a gradle run if the first.  
However, they can also be launched with 

    gradle test  
    firefox build/reports/tests/index.html  

After the tests are done, Gradle calls the tool JaCoCo which will build a precise report about how thoroughly the code was covered. This report is available at : 

    build/reports/jacoco/test/html/index.html

## Launching tests

For instance, in order to launch the tests of the crypt module only

    gradle test --tests crypt*

For instance, in order to launch only the test ItemValidatorTest.java

    gradle -Dtest.single=ItemValidatorTest test

## Continuous Integration

We are using Travis CI for continuous integration.
Everytime commits are pushed to github, Travis is notified and build the last version of SXP on its servers. It also run all the tests. Results are available for anyone to consult at this address : https://travis-ci.org/Hartbook/SXP.

## Conventions for test files

Tests files locations follow the gradle convention: e.g. src/test/java/crypt/impl contains the tests for the implementation files of the crypt module.

Tests files names follow the convention XTest, where X is the name of the class being tested.

Tests files contents follow the JUnit convention.

    package crypt.impl; //locate yourself in same package as class being tested

    import static org.junit.Assert.*; //JUnit
    import org.junit.Test;

    import ...; //other dependencies 

    public class XTest {
    	private static final String plainText = "tatata";
	
    	@Test   //annotate this as a test
    	public void test() { //name of method does not matter, often that of the method being tested
    		...
    		assertTrue(...);
    	}
    }

## Test of GUI

The Javascript GUI of SXP is tested via the Java library Selenium. It consists of JUnits tests for simplicity.
Tests are located inside src/test/java/GUI/.
Selenium require a recent version of Firefox so it is not compatible with every computer.
The tests are not compatible with our computers at Aix-Marseille University, so we fully commented them ; if your computer runs a recent version of firefox you can uncomment the code.
We only ever ran this test on Windows, we're unsure if it is suitable for Linux.

The test verify that the webpage contains every element needed. For instance this part of the test is asserting the presence of a login form : 

        WebElement NameInput=null;
        WebElement PasswordInput =null;
        try{
            NameInput = driver.findElement(By.id("login"));
            PasswordInput =driver.findElement(By.id("password"));
        } catch(Exception e){fail("login password not found");}

To add a new test similar to this one we need to find the id of page elements. This can be done in Firefox by toggling the inspector (ctrl + shift + i).

## Test of Rest Server

Every test of src/test/java is a unit test, except src/test/java/controller/* which is a system test.
This test emulate the use of a client by directly sending http requests to the Server (using Curl).
It only has be tested with GNU/Linux, it requires the tool Curl. It may require some minor modifications in order to get this test to work under Windows.

## Issues / TODO

At the moment the code coverage is of 81%, the majority of the remaining 9% consists of the Network module.
We failed to test anything involving JXTA Peers because of an error that is reproduced in the file src/test/java/network/impl/TestBug.java.
The error seems to appear when we try to start up a new JXTA peer just after the current one was set down. For instance if we create a peer in test#1, shut it down at the end of the test ; we are still unable to start a new peer in test#2.

