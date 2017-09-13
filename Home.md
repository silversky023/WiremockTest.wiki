# WireMock
**WireMock** is used along with **Junit** to write mock test cases. 

----
## Introduction
**Wiremock** is generally used to stub pre-defined responses for a request and mock the test. **Wiremock-standalone** is used to record and playback the requests and responses from a service, thus mocking it.
In this example i will explain the usage of wiremock standalone server and its configuration to achieve the **record and playback** type mocking.

----

## Standalone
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

----
## Java implementation of the standalone
### Starting the mock server
To start the mock server, we can use the @BeforeClass annotation. 

> note : @BeforeClass is a static method

> note: Spring does not allow non-static to static injection


Here i am using the core java utils **Properties api **to get the values from the properties file, because we need to import non-static variables into a static context and spring does not allow that. 
By doing this, wiremock will start a mockserver and proxies the service that needs to be mocked through the mock server. For example
- mock server - localhost:9090
- proxied service - localhost:8082
If we call localhost:9090/start it will run localhost:8082/start internally and gives us the output.
By proxying through the mock server we can access wiremock's **record and playback **functionality.

```java
	@BeforeClass
	public static void setUp() throws IOException, InterruptedException {
		// To get values from properties file into static context
		Properties properties = new Properties();
		InputStream inputStream = new FileInputStream("application.properties");
		properties.load(inputStream);
		// proxying BalanceService
		MockHelper.mockServerStart(
				properties.getProperty("wiremock.proxyHost", "localhost"),
				Integer.parseInt(properties.getProperty("wiremock.proxyPort")),
				Integer.parseInt(properties.getProperty("wiremock.port", "9999")));
	}
```

This is the function that will be called from the test, which then starts the mock server. By setting the ** record ** flag in the application.properties file we can do the following
- true - runs the actual test and stubs the request and response
- false - mocks the test by playing back the recorded stubs

```java
	public static void mockServerStart(String proxyHost, int proxyPort, int mockPort) throws IOException,
			InterruptedException {

		// setting options required by wiremock
		MockHelper mockHelper = new MockHelper();
		mockHelper.setOptions();
		log.info(" [x] Root dir : " + mockHelper.wireMockRootDir);
		// create root directories if necessary
		createDirectories(mockHelper);
		// initialising wiremock
		wireMockServer = new WireMockServer(WireMockConfiguration.options()
				.port(mockPort)
				.withRootDirectory(mockHelper.wireMockRootDir)
		// .notifier(new ConsoleNotifier(true))
		);
		wireMockServer.start();
		log.info(" [x] Starting mock server");
		log.info(" [x] Starting mock server recording");
		if (mockHelper.wireMockRecord) {
			// cleaning the previous stubs else it keeps on creating new files without deleting the older ones
			cleanDirectories(mockHelper);
			wireMockServer.startRecording("http://" + proxyHost + ":" + proxyPort);
		}
	}
```

### Stopping the mock server
To stop the mock server we can use the @AfterClass annotation
> note: @AfterClass is a static method

```java
	@AfterClass
	public static void shutdown() throws IOException, InterruptedException {
		MockHelper.mockServerStop();
		Thread.sleep(5000);
	}
```

This is the function that wil be called by the @AfterClass method. 
When stub recording is turned on, the function stops stops the recording and then the server and during the mock testing, the function can directly stop the server.

```java
	public static void mockServerStop() throws IOException
	{
		MockHelper mockHelper = new MockHelper();
		mockHelper.setOptions();
		if (mockHelper.wireMockRecord)
		{
			wireMockServer.stopRecording();
		}
		wireMockServer.stop();
	}			
```

----
## Usage
Start the tests with the **record flag** set to ** true**, this will start the recording process and stubs the requests and responses. This will also run the actual tests.
To mock the tests with the already stubbed data, start the test with the **record flag** set to **false**.

----
### Scenarios
When there are *more than one step* in a test invloving the *same request, *wiremock names each request with a scenario name and point it towards the next one. Example

```json
  "uuid" : "f7215f1b-0764-4fd3-81f0-ae48b61ad980",
  "persistent" : true,
  "scenarioName" : "scenario-query-160483",
  "requiredScenarioState" : "Started",
  "newScenarioState" : "scenario-query-160483-2"
```

```json
  "uuid" : "1e926959-3dce-41ab-a2ae-bcb97395b0de",
  "persistent" : true,
  "scenarioName" : "scenario-query-160483",
  "requiredScenarioState" : "scenario-query-160483-2",
  "newScenarioState" : "scenario-query-160483-3"
```

By doing this, when the tests are mocked, the sequence of the *request-response* is maintained.

----
