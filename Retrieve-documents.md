<h1>How to Retrieve Documents ...</h1>
<p>(<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/get-dms-objects-objectid-contents-file?' target="_blank">yuuvis API, GET document content by ID</a>)</p>
<p>This "How to" describes various ways to retrieve documents (objects) using the yuuvis<sup>®</sup> API. Note that to be able to access documents (objects), they must already be imported and stored in the system (<a href="https://yuuvis.io/how-to/import" target="_blank">Import and Store Documents (Objects)...</a>).</p>
<div>
    <p id="DeletingDocumentsviaCoreAPI-Requirements"><b>Getting Ready</b></p>
    <ul>
        <li>Do you have your <a href="https://yuuvis.io/how-to/buildtool" target="_blank">Build tool</a>?</li>
        <li>Have you configured your client for <a href="https://yuuvis.io/how-to/requests" target="_blank">HTTP requests</a>?</li>
		<li>Do you have permission to read and delete documents (objects)? Check your subscription.</li>
		<!-- <li>We currently work on a complete code sample in our Git repository ...</li> -->
		<li>Check out our <a class="external-link" href="https://github.com/yuuvis" rel="nofollow" target="_blank">Git repository</a>.</li>
    </ul>
</div>
<p id="RetrievingDocumentsviaCoreAPI-TableofContents"><b>Table of Contents</b></p>
<div>
    <ul>
            <li><a href='#RetrievingDocumentsviaCoreAPI-RetrievingDocumentsviaObjectID'>Retrieving Documents via Object ID</a></li>
            <li><a href='#RetrievingDocumentsviaCoreAPI-RetrievingDocumentsviaSearchEndpoint'>Retrieving Documents via Search Endpoint</a></li>
    </ul>
</div>
<h2 id="RetrievingDocumentsviaCoreAPI-RetrievingDocumentsviaObjectID">Retrieving Documents via Object ID</h2>
<p>The direct access to a document (object) takes place via its unique identifier - the <i>objectId</i>.</p> 
<p>To retrieve the current version of the document's metadata in JSON format, you send a GET request to the URL <code>/dms/objects/{objectId}</code> (<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsByObjectIdGet?' target="_blank">Get document metadata by ID</a> endpoint).</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Retrieving Current metadata</b></div>
    <div>
        <pre>String objectId = &quot;1234567890&quot;; //example-objectId
Request metadataRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl+ &quot;/dms/objects/&quot; + objectId)
        .get().build();
Response metadataResponse = client.newCall(metadataRequest).execute();
String metadataResponseString = metadataResponse.body().string();</pre>
    </div>
</div>
<p></p>
<p>To retrieve the current content file of a document (object), you send a GET request to the URL <code>/dms/objects/{objectId}/contents/file</code> (<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/get-dms-objects-objectid-contents-file?' target="_blank">GET document content by ID</a> endpoint).</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Retrieving Current Content File</b></div>
    <div>
        <pre>Request contentRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl+ &quot;/dms/objects/&quot; + objectId + &quot;/contents/file&quot;)
        .get().build();</pre>
    </div>
</div>
<table>
<tr>
<th>Status Code</th>
<th>Meaning</th>
</tr>
<tr>
<th>200</th>
<th>OK</th>
</tr>
<tr>
<th>401</th>
<th>Unauthorized</th>
</tr>
<tr>
<th>404</th>
<th>Not Found</th>
</tr>
</table>
<!-- Is this important to mention - the endpoints are not available in our endpoint list  - see also Versioning | Updating Documents by ID -->
<p>If you want to request a specific version of the document, the endpoint to be called for the documents' metadata change to <code>/dms/objects/{objectId}/versions/{versionNr}</code> and for the documents' content to <code>/dms/objects/{objectId}/versions/{versionNr}/contents/file</code>. Please refer to <a href="https://yuuvis.io/how-to/update#UpdatingDocumentsviaCoreAPI-Versioningversioning" target="_blank">"Updating Documents .... | Versioning"</a>
<h2 id="RetrievingDocumentsviaCoreAPI-RetrievingDocumentsviaSearchEndpoint">Retrieving Documents via Search Endpoint</h2>
<p>The yuuvis<sup>®</sup> API provides a search endpoint (<code>/dms/objects/search</code>, <a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsSearchPost?' target="_blank">"Search documents by search query"</a> endpoint) that can process search queries written in the proprietary <a href="https://yuuvis.io/how-to/CMIS" rel="nofollow" target="_blank">CMIS-Based Query Language</a>. The search query is sent to the search endpoint in JSON format in the body of a POST request.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Query in JSON Format</b></div>
    <div>
        <pre>{
	&quot;query&quot;: {
		&quot;maxItems&quot;: 50,
		&quot;statement&quot;: &quot;SELECT * FROM enaio:object WHERE CONTAINS(&#39;European&#39;) AND Name Like &#39;E%&#39;&quot;,
		&quot;skipCount&quot;: 0
	}
}</pre>
    </div>
</div>
<p>This example query searches for all documents (objects) of type <em>enaio:object</em> whose content contains the string &quot;<em>European&quot;</em> and whose value of attribute <em>Name</em> begins with the character '<em>E'</em>.</p>
<table>
<tr>
<th>Status Code</th>
<th>Meaning</th>
</tr>
<tr>
<th>200</th>
<th>OK</th>
</tr>
<tr>
<th>401</th>
<th>Unauthorized</th>
</tr>
<tr>
<th>422</th>
<th>Invalid Query</th>
</tr>
</table>
<p>To create such a query object programmatically, a JSON library is needed to create the query JSON. You can use <a class="external-link" href="https://www.baeldung.com/java-org-json" rel="nofollow" target="_blank">org.json</a>, and add the following block to your Maven dependencies in the <code>pom.xml</code> of the Java project:</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>pom.xml</b></div>
    <div>
        <pre>&lt;dependency&gt;
    &lt;groupId&gt;org.json&lt;/groupId&gt;
    &lt;artifactId&gt;json&lt;/artifactId&gt;
    &lt;version&gt;20180813&lt;/version&gt;
&lt;/dependency&gt;</pre>
    </div>
</div>
<p>Now you can implement a method <code>createQueryJSON(String statement, int skipCount, int maxItems)</code> that creates a query object and returns it as a string. Send the string to the search endpoint in the request body of a POST request:</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Retrieving Documents via Search Endpoint</b></div>
    <div>
        <pre>public static String createQueryJSON(String statement, int skipCount, int maxItems) {
    JSONObject queryObject = new JSONObject();
    JSONObject queryAttributes = new JSONObject();
    queryAttributes.put(&quot;statement&quot;, statement);
    queryAttributes.put(&quot;skipCount&quot;, skipCount);
    queryAttributes.put(&quot;maxItems&quot;, maxItems);
    queryObject.put(&quot;query&quot;, queryAttributes);
    return queryObject.toString();
}
String query = createQueryJSON(&quot;SELECT * FROM enaio:object WHERE CONTAINS(&#39;Europan&#39;) AND Name Like &#39;E%&#39;&quot;, 0, 50);
Request attributeSearchRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;/dms/objects/search&quot;)
        .post(RequestBody.create(MediaType.parse(&quot;application/json; charset=utf-8&quot;), query))
        .build();
Response attributeSearchResponse = client.newCall(attributeSearchRequest).execute();
System.out.println(attributeSearchResponse.body().string());</pre>
    </div>
</div>
<p>The expected response is a list of documents (objects) with metadata matching the search query, which can also be an empty list.</p>