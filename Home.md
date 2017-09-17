# WireMock
**WireMock** is used along with **Junit** to write mock test cases. 
</br>

### Introduction
**Wiremock** is generally used to stub pre-defined responses for a request and mock the test. **Wiremock-standalone** is used to record and playback the requests and responses from a service, thus mocking it.
In this example i will explain the usage of wiremock standalone server and its configuration to achieve the **record and playback** type mocking.
</br>

### Standalone
Run the below command in command window (cmd -> windows, bash -> linux)

```bash
java -jar wiremock-standalone-2.8.0.jar
```

This will start the standalone server in its default port *8080. *

To proxy a service (or) a website run the following command.

```bash
java -jar wiremock-standalone-2.8.0.jar --port <port> --proxy-all <service/website>
```

Upon running this command, mock server wil  start in the desired *<port> *and proxies the given *<service/website>. *By doing so we can access the <service/website> through *http://localhost:<port>*.
In the same time, two folders will be created at the path of *wiremock-standalone-2.8.0.jar *file,
- mappings - contains files which has *request and response* definition.
- __files - contains files which has the *body of the response* and other resources.

To start recording run the following command.

```bash
java -jar wiremock-standalone-2.8.0.jar --port <port> --proxy-all <service/website> --record-mappings
```
Upon running the above command, whenever we hit the mockserver with a request, it proxies the request the original server and records the *request-response* and places them in *mapping* folder. 
Example mapping .json file

```json
{
  "id" : "1e926959-3dce-41ab-a2ae-bcb97395b0de",
  "name" : "balance_query_160483",
  "request" : {
    "url" : "/Balance/query/160483",
    "method" : "GET"
  },
  "response" : {
    "status" : 200,
    "body" : "{\"service\":{\"serviceUser\":{\"lastName\":\"manib\",\"phoneNumbers\":{\"phoneNumber\":[]}},\"serviceId\":\"160483\",\"type\":\"1\",\"name\":\"null manib\",\"languageCode\":1,\"address\":{\"bNumber\":\"B-31\",\"streetName\":\" \",\"streetNumber\":\" \",\"postalCode\":\"3922      \",\"city\":\"AAPPILATTOQ NANORTALIK\",\"country\":\"304\",\"postBox\":\" \"},\"spendingControl\":{},\"accountId\":\"21000748\",\"balances\":{\"balance\":[{\"balanceId\":1,\"accountId\":21000748,\"serviceId\":160483,\"serviceIdResets\":0,\"balanceCategory\":\"2\",\"unit\":\"1\",\"paymentType\":\"1\",\"expirationDate\":\"24.08.2018T00:00:00-02:00\",\"availableBalance\":1300.0,\"balanceStatus\":\"2\",\"currencyCode\":\"45\",\"totalBalance\":1300.0,\"limitType\":\"1\"},{\"balanceId\":5,\"accountId\":21000748,\"serviceId\":160483,\"serviceIdResets\":0,\"balanceCategory\":\"\",\"unit\":\"3\",\"paymentType\":\"\",\"availableBalance\":0.0,\"balanceStatus\":\"2\",\"currencyCode\":\"\",\"totalBalance\":0.0,\"limitType\":\"\"},{\"balanceId\":4,\"accountId\":21000748,\"serviceId\":160483,\"serviceIdResets\":0,\"balanceCategory\":\"\",\"unit\":\"4\",\"paymentType\":\"\",\"availableBalance\":0.0,\"balanceStatus\":\"2\",\"currencyCode\":\"\",\"totalBalance\":0.0,\"limitType\":\"\"},{\"balanceId\":6,\"accountId\":21000748,\"serviceId\":160483,\"serviceIdResets\":0,\"balanceCategory\":\"\",\"unit\":\"2\",\"paymentType\":\"\",\"availableBalance\":0.0,\"balanceStatus\":\"2\",\"currencyCode\":\"\",\"totalBalance\":0.0,\"limitType\":\"\"},{\"balanceId\":30,\"accountId\":21000748,\"serviceId\":160483,\"serviceIdResets\":0,\"balanceCategory\":\"\",\"unit\":\"1\",\"paymentType\":\"\",\"availableBalance\":9999999.99999,\"balanceStatus\":\"2\",\"currencyCode\":\"45\",\"totalBalance\":9999999.99999,\"limitType\":\"\"},{\"balanceId\":29,\"accountId\":21000748,\"serviceId\":160483,\"serviceIdResets\":0,\"balanceCategory\":\"\",\"unit\":\"212\",\"paymentType\":\"\",\"availableBalance\":2.0,\"balanceStatus\":\"2\",\"currencyCode\":\"\",\"totalBalance\":2.0,\"limitType\":\"\"},{\"balanceId\":18,\"accountId\":21000748,\"serviceId\":160483,\"serviceIdResets\":0,\"balanceCategory\":\"\",\"unit\":\"3\",\"paymentType\":\"\",\"availableBalance\":0.0,\"balanceStatus\":\"2\",\"currencyCode\":\"\",\"totalBalance\":0.0,\"limitType\":\"\"}]},\"serviceStatus\":\"2\",\"offer\":{\"offerId\":1},\"isPublic\":true,\"activationDate\":\"10.10.2016T09:27:53-02:00\",\"serviceIdResets\":0,\"extendedDataList\":[{\"parameterName\":\"IS_VISIBLE\",\"integerValue\":\"1\"}]}}",
    "headers" : {
      "X-Content-Type-Options" : "nosniff",
      "X-XSS-Protection" : "1; mode=block",
      "Cache-Control" : "no-cache, no-store, max-age=0, must-revalidate",
      "Pragma" : "no-cache",
      "Expires" : "0",
      "X-Frame-Options" : "DENY",
      "Strict-Transport-Security" : "max-age=31536000 ; includeSubDomains",
      "X-Application-Context" : "BalanceService:Comverse,dev,RestClient:8082",
      "Content-Type" : "application/json;charset=UTF-8",
      "Date" : "Tue, 12 Sep 2017 08:37:29 GMT"
    }
  },
  "uuid" : "1e926959-3dce-41ab-a2ae-bcb97395b0de",
  "persistent" : true,
  "scenarioName" : "scenario-query-160483",
  "requiredScenarioState" : "scenario-query-160483-2",
  "newScenarioState" : "scenario-query-160483-3"
}
```
</br>

### Java implementation of the standalone

**HoverFly** is a better alternative to WireMock, as long as you are mocking the unit tests and not the integration tests. 

> UnitTests : Tests written to test all the individual functions in the service.

> IntegrationTests : Tests written to test flows used in the service.

HoverFly does **reverse-proxying**, so that we dont need to run an additional server in an additional port. But HoverFly fails at a place where you want to test the same endpoint and get different outputs. HoverFly records only one response for every request. WireMock overcomes this hassle by using a concept called **Scenarios**. The Scenarios lets you to record multiple responses for the same request and keeps track of them too.

The flip side of WireMock is, we have to create an **additional server** (mock server) through which the original service is proxied and we can record the request-response through the mock server. Due to this every time we want to mock a service we have to run two servers at a time (original server and mock server). But the mockserver is light weight and does not put burden performance-wise. The creation of the mock server is taken care by WireMockServer itself, we don't have to create any additional implementation for that.

### Record/Playback

If you want to manually stub all the responses for a test, then using wiremock in its simplest form is more than enough. There are a bunch of examples online and they are easier to follow. But if you want to make a record/playback configuration using wiremock then a little extra configuration is needed. This configuration uses the WireMockServer class and added configurations to acheive the record/playback function.

You have to manually configure the **start/stop** of the server and there are some additional stuff which will make your life easier (less hassle). The below code is the function that I use to start the server.

```java
public static void mockServerStart() throws IOException, InterruptedException
    {
        log.info(" [x] Root dir : " + wireMockRootDir);
        log.info(" [x] Mock Port : " + wireMockPort);
        log.info(" [x] Proxy Port : " + proxyPort);
        log.info(" [x] Record : " + wireMockRecord);
        wireMockServer = new WireMockServer(WireMockConfiguration.options()
                                            .port(wireMockPort)
                                            .withRootDirectory(wireMockRootDir)
                                            .notifier(new ConsoleNotifier(true)));
        createDirectories();
        log.info(" [x] Starting mock server");
        wireMockServer.start();
        startRecording();
    }
```
</br>

To be blunt, i am just setting a few required options to the WireMockServer and starting the server. You can use any means necessary to set the options, I personally use static variables which makes it a tad bit easier. Once the mock server is started we have to ecplicitly start the recording process by calling `startRecording()` function.

> note : WireMockServer searches for a folder named 'mappings' in the root directory mentioned, to save the recorded files. That's why i am creating it.

> note : creating the folder also plays it s part in recording/playback. We will discuss it later.

```java
private static void startRecording()
    {
        if (wireMockRecord)
        {
            log.info(" [x] Starting mock server recording");

            wireMockServer.startRecording(proxyHost + ":" + proxyPort);
        }
    }
```
</br>

I use a boolean switch `wireMockRecord` the start and stop the recording process. Once the stubs are recorded we can just turn it OFF, so that the stubs will be played back the next time we run the tests.

> note : The mock server must be started for recording as well as playback

To make the code a little more easier, I start/stop the recording process by checking if the **folder containing the stubs exists or not**. By doing this all you need to do, to record again is delete the folder. Yes that's it!!!!!!. if the folder exists the mode will be playback else the mode will be on record.

> note : If you want to run the actual test without mocking, just delete the folders and let wiremock record again. This will run the actual tests and not mock.

```java
private static void setRecord()
    {
        if(new File(wireMockRootDir + "mappings").exists())
            wireMockRecord = false;
    }
```
</br>

> note : If you want to record again, make sure you delete the whole folder. Just deleting a few files will just fail the tests.

Once all the tests are run, the recording and the server must be stopped, in that order.

```java
public static void mockServerStop()
    {
        if (wireMockRecord)
        {
            wireMockServer.stopRecording();
        }
        wireMockServer.stop();
    }
```
</br>

If the service is in playback mode, then we don't have to stop the recording because it is not recording in the first place. 

By now you wll have a good idea, that before the tests are run we have to start the server and the recording process if necessary and when the tests are run we have to stop the recording if necessary and the server. In Junit we can do this in two ways
- using @BeforeClass for starting and @AfterClass for stopping
- using @ClassRule which does the above in one line.

To create a ClassRule, you have to create a class and implement a couple of interfaces and then implement their methods.

```java
public class MockClassRule implements TestRule, MethodRule
```
</br>

```java
    public MockClassRule (int proxyPort)
    {
        try
        {
            MockHelper.setOptions(proxyPort);
        }
        catch(Exception e)
        {
            e.printStackTrace();
        }
    }
```
</br>

```java
    @Override
    public Statement apply(Statement statement, Description description)
    {
        return new Statement()
        {
            @Override
            public void evaluate() throws Throwable
            {
                MockHelper.mockServerStart();

                statement.evaluate();

                MockHelper.mockServerStop();
            }
        };
    }

    @Override
    public Statement apply(Statement statement, FrameworkMethod frameworkMethod, Object o)
    {
        return this.apply(statement, Description.EMPTY);
    }
```
</br>

This code completely dissolves the **8 liner** in junit test classes and lets us configure the rules in **one line**.

```java
@ClassRule
	public static MockClassRule mockClassRule = new MockClassRule(8082);
```

> note : Default port for mock server is 8080. We can manually specify port using `WireMockConfiguration.options().port(<port>)`

The above line takes care of the jobs of @BeforeClass and @AfterClass. To explain it simply, the code above `statement.evaluate();` in the first overriden code, runs when the test class starts (just like @BeforeClass) and the code below it will run after all the tests are complete (just like @AfterClass). By having this two configurations in your project, you can record/playback the tests whenever you want to.
- one class for WireMockServer setUp
- one for creating ClassRule.
</br>

There are still some quirks that are not convinient to me, but I am working on it. Will put them here as soon as i get them done.