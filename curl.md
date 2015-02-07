The following section provides some examples how to use the commandline tool 'curl' to test the Imixs-Microservice.

If you want to test the Imixs Rest API you need to authenticate aginst the server using basic authentification. This is an example how to send username/password along with a GET request:

    curl --user admin:mypassword http://localhost:8080/imixs-microservice/workflow/worklist
This examples returns the worklist for the User 'admin' from a Imixs-Workflow Rest Service running on localhost port 8080.

If you don't specify the media type Imixs-Workflow will return an HTML output. You can see this also in your Browser. But Imixs-Workflow also supports the media types JSON and XML. To request the same URL in JSON you can add a Header parameter like this:

    curl --user admin:mypassword -H "Accept: application/json" http://localhost:8080/imixs-microservice/workflow/worklist
or if you want to get the same response in XML format:

    curl --user admin:mypassword -H "Accept: application/xml" http://localhost:8080/imixs-microservice/workflow/worklist
If you know the UniqueID of a workitem, which is included in the worklist result you can also request a single Workitem from the Imixs-Workflow. See the following curl example to request a workitem in JSON format:

    curl --user admin:adminadmin -H "Accept: application/json" http://localhost:8080/imixs-microservice/workflow/workitem/14b65352f58-259f4f9b
This example returns the content of the Workitem with the UniqueID '14b65352f58-259f4f9b'. You can also restrict the result to a subset of properties when you add the query parameter 'items':

    curl --user admin:adminadmin -H "Accept: application/json" http://localhost:8080/imixs-microservice/workflow/workitem/14b65352f58-259f4f9b?items=txtname;$processid

