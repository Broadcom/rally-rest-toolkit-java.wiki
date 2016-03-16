##Introduction

The Java Toolkit for Rally REST API provides an intuitive Java API for accessing your Rally Data.

It provides a rich set of capabilities for querying, along with methods for creating, reading, updating, and deleting individual items.

[Download](https://github.com/RallyTools/RallyRestToolkitForJava/releases/download/v2.2.1/rally-rest-api-2.2.1.jar)

[Full API documentation](http://rallytools.github.io/RallyRestToolkitForJava/)

[Web Services API documentation](https://rally1.rallydev.com/slm/doc/webservice)

## Setup

Create a new Java project in your favorite IDE.

#### Manual
Add [rally-rest-api-2.2.1.jar](https://github.com/RallyTools/RallyRestToolkitForJava/releases/download/v2.2.1/rally-rest-api-2.2.1.jar) appropriate to your version of JDK to your classpath.

You will also need to add the following jars:

*   httpcore-4.2.4.jar
*   httpclient-4.2.5.jar
*   commons-logging-1.1.1.jar
*   commons-codec-1.6.jar
*   gson-2.2.4.jar

All the jars except gson-2.1.jar can be found in [httpcomponents-client-4.2.5-bin.zip](http://archive.apache.org/dist/httpcomponents/httpclient/binary/httpcomponents-client-4.2.5-bin.zip) in the archives for the Apache httpcomponents project.

The gson-2.2.4.jar file can be found in [google-gson-2.2.4-release.zip](http://google-gson.googlecode.com/files/google-gson-2.2.4-release.zip) on Google Code.

#### Managed (Maven)
Add the rally-rest-api dependency to your pom.xml:

<xml>

	<dependency>
	    <groupId>com.rallydev.rest</groupId>
	    <artifactId>rally-rest-api</artifactId>
	    <version>2.2.1</version>
	</dependency>

</xml>

## Usage

In your main method, instantiate a new [RallyRestApi]
(https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html):

<java>

	RallyRestApi restApi = new RallyRestApi(new URI("https://rally1.rallydev.com"), "_fad8f7HD348");

</java>

<p>The parameters for [RallyRestApi](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html) are as follows:

<table><tbody>
<tr>
<th>Parameter</th>
<th>Description</th>
<th>Example</th>
</tr>
<tr>
<td>server*</td>
<td>The Rally server to connect to.</td>
<td><font face= Courier, Courier New, monospace><font color ="#0000FF">"https://rally1.rallydev.com"</font></font></td>
</tr>
<tr>
<td>apiKey*</td>
<td>The API Key to connect to Rally with.</td>
<td><font face= Courier, Courier New, monospace><font color ="#0000FF">"_fad8f7HD348"</font></font></td>
</tr>
</tbody></table>
&nbsp; * = required parameter

[Need help generating API Keys?](https://help.rallydev.com/rally-application-manager)

## <a name="Java-PublicMethods"></a>Public Methods

[RallyRestApi](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html) exposes the following public methods:

#### Create
- Method Name: <code>[com.rallydev.rest.RallyRestApi.create](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#create)</code>
- Parameters: <code>[CreateRequest](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/request/CreateRequest.html) request*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Create the object described by the request parameter. Returns a <code>[CreateResponse](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/response/CreateResponse.html)</code> object containing the results of the request.
- Example:

<java>

	JsonObject newDefect = new JsonObject();
	newDefect.addProperty("Name", "Test Defect");
	CreateRequest createRequest = new CreateRequest("defect", newDefect);
	CreateResponse createResponse = restApi.create(createRequest);

</java>

#### Get
- Method Name: <code>[com.rallydev.rest.RallyRestApi.get](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#get)</code>
- Parameters: <code>[GetRequest](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/request/GetRequest.html) request*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Retrieve the object described by the request parameter.  Returns a <code>[GetResponse](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/response/GetResponse.html)</code> object containing the results of the request.
- Example:

<java>

    GetRequest getRequest = new GetRequest("/defect/1234.js");
    GetResponse getResponse = restApi.get(getRequest);

</java>

#### Update
- Method Name: <code>[com.rallydev.rest.RallyRestApi.update](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#update)</code>
- Parameters: <code>[UpdateRequest](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/request/UpdateRequest.html) request*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Update the object described by the request parameter.  Returns a <code>[UpdateResponse](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/response/UpdateResponse.html)</code> object containing the results of the request.
- Example:

<java>

    JsonObject updatedDefect = new JsonObject();
    updatedDefect.addProperty("State", "Fixed");
    UpdateRequest updateRequest = new UpdateRequest("/defect/1234.js", updatedDefect);
    UpdateResponse updateResponse = restApi.update(updateRequest);

</java>


#### Update Collection
- Method Name: <code>[com.rallydev.rest.RallyRestApi.updateCollection](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#updateCollection)</code>
- Parameters: <code>[CollectionUpdateRequest](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/request/CollectionUpdateRequest.html) request*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Add items to, or remove items from the collection specified in the request parameter.  Returns a <code>[CollectionUpdateResponse](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/response/CollectionUpdateResponse.html)</code> object containing the results of the request.
- Example:

<java>

    JsonArray tagRefs = new JsonArray();
    JsonObject tagRef = new JsonObject();
    tagRef.addProperty("_ref", "/tag/12345");
    tagRefs.add(tagRef);

    CollectionUpdateRequest defectTagCollectionAddRequest = new CollectionUpdateRequest("/defect/23456/tags", tagRefs, true);
    storyTagCollectionAddRequest.setFetch(new Fetch("Name"));
    CollectionUpdateResponse defectTagCollectionAddResponse = restApi.updateCollection(defectTagCollectionAddRequest);
            
</java>

#### Delete
- Method Name: <code>[com.rallydev.rest.RallyRestApi.delete](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#delete)</code>
- Parameters: <code>[DeleteRequest](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/request/DeleteRequest.html) request*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Delete the object described by the request parameter.  Returns a [DeleteResponse](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/response/DeleteResponse.html) object containing the results of the request.
- Example:

<java>

    DeleteRequest deleteRequest = new DeleteRequest("/defect/1234.js");
    DeleteResponse deleteResponse = restApi.delete(deleteRequest);

</java>

#### Query
- Method Name: <code>[com.rallydev.rest.RallyRestApi.query](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#query)</code>
- Parameters: <code>[QueryRequest](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/request/QueryRequest.html) request*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Query for objects matching the specified request.  By default one page of data will be returned.  Paging will automatically be performed if a limit is set on the request.  Returns a <code>[QueryResponse](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/response/QueryResponse.html)</code>object containing the results of the request.
- Example:

<java>

    QueryRequest defectRequest = new QueryRequest("defect");

    defectRequest.setFetch(new Fetch("FormattedID", "Name", "State", "Priority"));
    defectRequest.setQueryFilter(new QueryFilter("State", "=", "Fixed").and(new QueryFilter("Priority", "=", "Resolve Immediately")));
    defectRequest.setOrder("Priority ASC,FormattedID ASC");

    defectRequest.setPageSize(25);
    defectRequest.setLimit(100);

    QueryResponse queryResponse = restApi.query(defectRequest);
</java>

#### setWsapiVersion
- Method Name: <code>[com.rallydev.rest.RallyRestApi.setWsapiVersion](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#setWsapiVersion)</code>
- Parameters: <code>String wsapiVersion*</code>
- <div>&nbsp; * = required parameter</div>
- Description:Specifies the version of Rally's web services API to use.  Defaults to v2.0
- Example:

<java>

    restApi.setWsapiVersion("v2.0");

</java>

#### getWsapiVersion
- Method Name: <code>[com.rallydev.rest.RallyRestApi.setWsapiVersion](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#getWsapiVersion)</code>
- Description: Returns the version of Rally's web services that the Toolkit is configured to use.
- Example:

<java>
    
	String version = restApi.getWsapiVersion();

</java>

#### setApplicationName
- Method Name: <code>[com.rallydev.rest.RallyRestApi.setApplicationName](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#setApplicationName(java.lang.String)</code>
- Parameters: <code>String name*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Set the name of your application.  This name can be whatever you wish, and is added to the request headers of any web service requests your application makes.  We encourage you to set this value, as it helps track usage of the toolkit.
- Example:

<java>

    restApi.setApplicationName("Universal Rally Data Extractor");

</java>

#### setApplicationVersion
- Method Name: <code>[com.rallydev.rest.RallyRestApi.setApplicationName](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#setApplicationVersion(java.lang.String)</code>
- Parameters: <code>String version*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Set the version of the application using the Java Toolkit.  This version can be whatever you wish, and is added to the request headers of any web service requests your application makes.
- Example:

<java>

    restApi.setApplicationVersion("1.1");

</java>

#### setApplicationVendor
- Method Name: <code>[com.rallydev.rest.RallyRestApi.setApplicationName](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#setApplicationVendor(java.lang.String)</code>
- Parameters: <code>String vendor*</code>
- <div>&nbsp; * = required parameter</div>
- Description: Set the vendor of the application using the Java Toolkit.  This name can be whatever you wish (usually your company name), and is added to the request headers of any web service requests your application makes.
- Example:

<java>

    restApi.setApplicationVendor("My Company, Inc.");

</java>

#### setProxy
- Method Name: <code>[com.rallydev.rest.RallyRestApi.setProxy](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#setProxy(java.net.URI)</code>
- Parameters: <code>java.net.URI proxy*, String userName, String password</code>
- <div>&nbsp; * = required parameter</div>
- Description: Set the proxy server to use, if you connect to Rally through a proxy server.  By default, no proxy is configured.  The userName and password parameters are optional, and are used if your proxy server requires authentication.
- Example:

<java>

    restApi.setProxy(new URI("http://myproxy.mycompany.com"), "MyProxyUsername", "MyProxyPassword");

</java>

#### close
- Method Name: <code>[com.rallydev.rest.RallyRestApi.close](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html#close)</code>
- Description: Closes open connections and releases resources.  You should always call this method before your application exits.
- Example:

<java>

    restApi.close();

</java>


## </a>Examples

The following code illustrates how to create, read, update, and delete a defect using the [RallyRestApi](https://rallytools.github.io/RallyRestToolkitForJava/com/rallydev/rest/RallyRestApi.html) object.

<java>

	import com.google.gson.JsonObject;
	import com.rallydev.rest.RallyRestApi;
	import com.rallydev.rest.request.CreateRequest;
	import com.rallydev.rest.request.DeleteRequest;
	import com.rallydev.rest.request.GetRequest;
	import com.rallydev.rest.request.UpdateRequest;
	import com.rallydev.rest.response.CreateResponse;
	import com.rallydev.rest.response.DeleteResponse;
	import com.rallydev.rest.response.GetResponse;
	import com.rallydev.rest.response.UpdateResponse;
	import com.rallydev.rest.util.Ref;
	
	import java.io.IOException;
	import java.net.URI;
	import java.net.URISyntaxException;
	
	public class CrudExample {
	
	    public static void main(String[] args) throws URISyntaxException, IOException {
	
	        //Create and configure a new instance of RallyRestApi
	        RallyRestApi restApi = new RallyRestApi(new URI("https://rally1.rallydev.com"), "_fad8f7HD348");
	        restApi.setApplicationName("CrudExample");
	
	        try {
	
	            //Create a defect
	            System.out.println("Creating defect...");
	            JsonObject newDefect = new JsonObject();
	            newDefect.addProperty("Name", "Test Defect");
	            CreateRequest createRequest = new CreateRequest("defect", newDefect);
	            CreateResponse createResponse = restApi.create(createRequest);
	            System.out.println(String.format("Created %s", createResponse.getObject().get("_ref").getAsString()));
	
	            //Read defect
	            String ref = Ref.getRelativeRef(createResponse.getObject().get("_ref").getAsString());
	            System.out.println(String.format("\nReading defect %s...", ref));
	            GetRequest getRequest = new GetRequest(ref);
	            GetResponse getResponse = restApi.get(getRequest);
	            JsonObject obj = getResponse.getObject();
	            System.out.println(String.format("Read defect. Name = %s, State = %s",
	                    obj.get("Name").getAsString(), obj.get("State").getAsString()));
	
	            //Update defect
	            System.out.println("\nUpdating defect state...");
	            JsonObject updatedDefect = new JsonObject();
	            updatedDefect.addProperty("State", "Fixed");
	            UpdateRequest updateRequest = new UpdateRequest(ref, updatedDefect);
	            UpdateResponse updateResponse = restApi.update(updateRequest);
	            obj = updateResponse.getObject();
	            System.out.println(String.format("Updated defect. State = %s", obj.get("State").getAsString()));
	
	            //Delete defect
	            System.out.println("\nDeleting defect...");
	            DeleteRequest deleteRequest = new DeleteRequest(ref);
	            DeleteResponse deleteResponse = restApi.delete(deleteRequest);
	            if (deleteResponse.wasSuccessful()) {
	                System.out.println("Deleted defect.");
	            }
	
	        } finally {
	            //Release all resources
	            restApi.close();
	        }
	    }
	}

</java>


The following code illustrates how to query for the top 5 highest priority defects:

<java>

	import com.google.gson.JsonElement;
	import com.google.gson.JsonObject;
	import com.rallydev.rest.RallyRestApi;
	import com.rallydev.rest.request.QueryRequest;
	import com.rallydev.rest.response.QueryResponse;
	import com.rallydev.rest.util.Fetch;
	import com.rallydev.rest.util.QueryFilter;
	
	import java.io.IOException;
	import java.net.URI;
	import java.net.URISyntaxException;
	
	public class QueryExample {
	
	    public static void main(String[] args) throws URISyntaxException, IOException {
	
	        //Create and configure a new instance of RallyRestApi
	        RallyRestApi restApi = new RallyRestApi(new URI("https://rally1.rallydev.com"), "_fad8f7HD348");
	        restApi.setApplicationName("QueryExample");
	
	        try {
	
	            System.out.println("Querying for top 5 highest priority unfixed defects...");
	
	            QueryRequest defects = new QueryRequest("defect");
	
	            defects.setFetch(new Fetch("FormattedID", "Name", "State", "Priority"));
	            defects.setQueryFilter(new QueryFilter("State", "<", "Fixed"));
	            defects.setOrder("Priority ASC,FormattedID ASC");
	
	            //Return up to 5, 1 per page
	            defects.setPageSize(1);
	            defects.setLimit(5);
	
	            QueryResponse queryResponse = restApi.query(defects);
	            if (queryResponse.wasSuccessful()) {
	                System.out.println(String.format("\nTotal results: %d", queryResponse.getTotalResultCount()));
	                System.out.println("Top 5:");
	                for (JsonElement result : queryResponse.getResults()) {
	                    JsonObject defect = result.getAsJsonObject();
	                    System.out.println(String.format("\t%s - %s: Priority=%s, State=%s",
	                            defect.get("FormattedID").getAsString(),
	                            defect.get("Name").getAsString(),
	                            defect.get("Priority").getAsString(),
	                            defect.get("State").getAsString()));
	                }
	            } else {
	                System.err.println("The following errors occurred: ");
	                for (String err : queryResponse.getErrors()) {
	                    System.err.println("\t" + err);
	                }
	            }
	
	        } finally {
	            //Release resources
	            restApi.close();
	        }
	    }
	}

</java>