# WireMock
**WireMock** is used along with **Junit** to write mock test cases. 
</br>

## Introduction
**Wiremock** is generally used to stub pre-defined responses for a request and mock the test. **Wiremock-standalone** is used to record and playback the requests and responses from a service, thus mocking it.
In this example i will explain the usage of wiremock standalone server and its configuration to achieve the **record and playback** type mocking.
</br>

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
</br>

## Java implementation of the standalone

```java
package com.example.resttest.helper;

import com.github.tomakehurst.wiremock.WireMockServer;
import com.github.tomakehurst.wiremock.common.ConsoleNotifier;
import com.github.tomakehurst.wiremock.common.SingleRootFileSource;
import com.github.tomakehurst.wiremock.core.WireMockConfiguration;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;

/**
 * Created by Finn on 10-09-2017.
 */
public class MockHelper
{
    // Logger
    private static Logger log = LoggerFactory.getLogger(MockHelper.class);

    // static fields
    private static String wireMockRootDir = "src\\test\\resources\\";
    private static int wireMockPort = 8080;
    private static Boolean wireMockRecord = true;
    private static String proxyHost = "http://localhost";
    private static int proxyPort;
    private static WireMockServer wireMockServer;

    // methods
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

    public static void mockServerStop()
    {
        if (wireMockRecord)
        {
            wireMockServer.stopRecording();
        }
        wireMockServer.stop();
    }


    // Helper Methods
    private static void startRecording()
    {
        if (wireMockRecord)
        {
            log.info(" [x] Starting mock server recording");

            if (proxyPort > 0)
                wireMockServer.startRecording(proxyHost + ":" + proxyPort);
            else
                wireMockServer.startRecording(proxyHost);
        }
    }

    private static void createDirectories()
    {
        log.info(" [x] Creating the directories");
        new SingleRootFileSource(wireMockRootDir + "mappings").createIfNecessary();
//        new SingleRootFileSource(wireMockRootDir + "__files").createIfNecessary();
    }


    // set different options
    public static void setOptions(int proxyPort) throws IOException
    {
        setRecord();
        MockHelper.proxyPort = proxyPort;
    }

    public static void setOptions(int port, int proxyPort) throws IOException
    {
        setRecord();
        MockHelper.proxyPort = proxyPort;
        wireMockPort = port;
    }

    public static void setOptions(int port, String  proxyHost, int proxyPort) throws IOException
    {
        setRecord();
        MockHelper.proxyHost = proxyHost;
        MockHelper.proxyPort = proxyPort;
        wireMockPort = port;
    }

    private static void setRecord()
    {
        if(new File(wireMockRootDir + "mappings").exists())
            wireMockRecord = false;
    }
}
```
</br>

```java
package com.example.resttest.helper;

import org.junit.rules.MethodRule;
import org.junit.rules.TestRule;
import org.junit.runner.Description;
import org.junit.runners.model.FrameworkMethod;
import org.junit.runners.model.Statement;
import org.springframework.beans.factory.annotation.Autowired;

/**
 * Created by Finn on 16-09-2017.
 */
public class MockClassRule implements TestRule, MethodRule
{
    // variables declaration
    private static int proxyPort;

    // constructor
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

    public MockClassRule (int mockPort, int proxyPort)
    {
        try
        {
            MockHelper.setOptions(mockPort, proxyPort);
        }
        catch(Exception e)
        {
            e.printStackTrace();
        }
    }

    public MockClassRule (int mockPort, String proxyHost, int proxyPort)
    {
        try
        {
            MockHelper.setOptions(mockPort, proxyHost, proxyPort);
        }
        catch(Exception e)
        {
            e.printStackTrace();
        }
    }

    // methods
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
}
```
</br>

```java
@ClassRule
	public static MockClassRule mockClassRule = new MockClassRule(9082, 8082);
```