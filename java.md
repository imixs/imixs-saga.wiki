This section shows some simple Java Examples how to access the Imixs-Microservice from Java. The Imixs-Microservice also provides some JUnit Tests which can be used to test more complex szenarios.

### Post a Workitem 

The following example shows how to post a wokitem in JSON Format:

    import org.imixs.workflow.ItemCollection;
    import org.imixs.workflow.services.rest.RestClient;
    ....
		RestClient restClient = new RestClient();
		restClient.setCredentials("admin", "adminadmin");
		String uri = "http://localhost:8080/imixs-microservice/workflow/workitem.json";
		// create a json test string
		String json = "{\"item\":["
				+ "     {\"name\":\"type\",\"value\":{\"@type\":\"xs:string\",\"$\":\"workitem\"}},"
				+ "     {\"name\":\"$modelversion\",\"value\":{\"@type\":\"xs:string\",\"$\":\"1.0.0\"}},"
				+ "     {\"name\":\"$processid\",\"value\":{\"@type\":\"xs:int\",\"$\":\"10\"}},"
				+ "     {\"name\":\"$activityid\",\"value\":{\"@type\":\"xs:int\",\"$\":\"10\"}},"
				+ "     {\"name\":\"txtname\",\"value\":{\"@type\":\"xs:string\",\"$\":\"test-json\"}}"
				+ "]}";

		try {
			int httpResult = restClient.postJsonEntity(uri, json);
			String sContent = restClient.getContent();
			// expected result 200
			Assert.assertEquals(200, httpResult);

			Assert.assertTrue(sContent.indexOf("txtname") > -1);
		} catch (Exception e) {

			e.printStackTrace();
			Assert.fail();
		}

This example uses the Imixs RestClient class which is providing a simple URL Reader to request and post workflow data. 