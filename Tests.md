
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

The Rest server is also performed from within a JUnit test, located at : src/test/java/controller/ControllerTest.java.
In this test we'll run a server and emulate a client by firing HTTP requests to the server. We can then analyze the server's response to ensure it is correct. The test follow a scenario that aim to test every SXP feature yet implemented, namely : 

    waitUntilServerIsReady();
    connectWithUnknownUser();
    subscribe();
    logout();
    connectWithKnownUser();
    checkEmptyItemList();
    addItem();
    checkItemList();
    checkItem();
    editItem();
    searchItem();
    checkAccount();

To send requests to the server we perform system calls to cURL, it has been made quite simple by the use of some utility functions. For instance this function connects to the server using identifiers 'cindy' & 'cindy' : 

    private void connectWithKnownUser() {
        String response = getResponseOf("api/users/login?login=cindy&password=cindy", null, null);
        token = getFieldValue(response, "token");
        userid = getFieldValue(response, "userid");
    }

The function getResponseOf takes an URL (minus the beginning that consists of the server ip), a list of headers and a list of datas. Headers are HTML headers in the same formats as the ones you could use in cURL, datas are JSON objects. The function returns a JSON object (as a String), it's the response of the server to the request. In our example `getResponseOf("api/users/login?login=cindy&password=cindy", null, null)`
The function getFieldValue takes a JSON object (as a String) and an identifier (as a String) and return the value of the field named by the identifier in the JSON object. In our example we use it to extract connection token and user id from the server's response, which we'll use later in the test.

To craft a new test you can follow these simple steps : 
 - Launch a server (./gradlew run)
 - Launch the GUI inside your Google Chrome browser (see [Launch GUI](https://github.com/Hartbook/SXP/wiki/Installation#launch-gui) part of this Wiki)
 - Toggle the Google Chrome's Inspector (ctrl + shift + i), search for network part.
 - Do the action you want to emulate in your test (creating an user for instance)
 - In the network part of the inspector, you'll be able to see the HTTP request the client sent to the server.
 - Right click this request, select 'copy as cURL'
 - Paste it somewhere comfortable to edit.
 - Now you can remove the useless parts of the requests, such as browser information for instance.
 - Every time you remove a part of the request, you can ensure it's still working by simply executing it in a terminal.
 - While you're at it you can examine the server response to your request displayed on the terminal. Think about how you'll verify the server sent an appropriate response inside your java test code.
 - Now that your request is minimal, you can 'convert' it as a Java call to 'getResponseOf' : The first argument will be the same as the first argument to cURL, minus the beginning that consists of the server ip. The second argument will be a list of string, each string is a HTML header, you can find these headers in the cURL command because they are preceded by -H. The third argument will be a list of string, each string is a JSON object, you can find these in you cURL command because they are preceded by --data-binary.

Here's another example where we build a request : 

    private void addItem(){
        List<String> headers = new ArrayList<String>();
        headers.add("Origin: file://");
        headers.add("Content-Type: application/json;charset=UTF-8");		
        headers.add("Accept: application/json, text/plain, */*");
        headers.add("Auth-Token: " + token);

        List<String> datas = new ArrayList<String>();
        datas.add ("{\"title\":\"Patates\",\"description\":\"Mes patates\"}");	
		
        String response = getResponseOf("api/items", headers, datas);		

## Issues / TODO

At the moment the code coverage is of 81%, the majority of the remaining 19% consists of the Network module.
We failed to test anything involving JXTA Peers because of an error that is reproduced in the file src/test/java/network/impl/TestBug.java.
The error seems to appear when we try to start up a new JXTA peer just after the current one was set down. For instance if we create a peer in test#1, shut it down at the end of the test ; we are still unable to start a new peer in test#2.

The GUI test using Selenium has not be tested on Linux and Travis, also it rely on a web browser (Firefox). Maybe there are better choice of tool than Selenium.

