<h1>How to Retrieve the History Entries of a Document ...</h1>
<p>(<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsHistoryByObjectIdGet?' target="_blank">yuuvis API, GET operation for a list of history entries by ID</a>)</p>
<p>This "How to" describes how to retrieve information on actions which have taken place around a document (object). Each action will be provided as single history entry for a stored document (object). In addition, the "How to" briefly describes which history entries are generated for a document (object) in general and what the structure looks like.</p>
<p>You can use the history of a stored document (object) to trace what actions happened from the creation of the document in the system, meaning the import, to the disappearance of the document from the system, the deletion. This also includes actions such as updating or retrieving the document (object).</p>
<div>
    <p id="RetrievingtheHistoryEntriesofaDocument-Requirements"><b>Getting Ready</b></p>
	<ul>
        <li>Do you have your <a href="https://yuuvis.io/how-to/buildtool" target="_blank">Build tool</a>?</li>
        <li>Have you configured your client for <a href="https://yuuvis.io/how-to/requests" target="_blank">HTTP requests</a>?</li>
		<li>Do you have permission to read and delete documents (objects)? Check your subscription.</li>
		<!-- <li>We currently work on a complete code sample in our Git repository ...</li> -->
		<li>Check out our <a class="external-link" href="https://github.com/yuuvis" rel="nofollow" target="_blank">Git repository</a>.</li>
    </ul>
</div>
<div>
<p id="RetrievingtheHistoryEntriesofaDocument-TableofContents"><b>Table of Contents</b></p>
    <div>
        <ul>
            <li><a href='#RetrievingtheHistoryEntriesofaDocument-TheHistoryEntry'>Structure of a History Entry</a></li>
            <li><a href='#RetrievingtheHistoryEntriesofaDocument-RetrieveHistoryEntriesofaDocument'>Retrieving History Entries of a Document</a></li>
            <li><a href='#RetrievingtheHistoryEntriesofaDocument-WhichHistoryEntriesAreThere?'>History Entry Types</a></li>
        </ul>
    </div>
</div>
<h2 id="RetrievingtheHistoryEntriesofaDocument-TheHistoryEntry">Structure of a History Entry</h2>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>How does the structure looks like ... </b></div>
    <div>
        <pre>{
    &quot;properties&quot;: {
        &quot;enaio:objectId&quot;: {
            &quot;value&quot;: 223439898
        },
        &quot;enaio:objectTypeId&quot;: {
            &quot;value&quot;: &quot;enaio:audit&quot;
        },
        &quot;enaio:baseTypeId&quot;: {
            &quot;value&quot;: &quot;item&quot;
        },
        &quot;enaio:createdBy&quot;: {
            &quot;value&quot;: &quot;353c631e-6a61-4e89-9512-8d275c826ce5&quot;
        },
        &quot;enaio:tenant&quot;: {
            &quot;value&quot;: &quot;default&quot;
        },
        &quot;enaio:creationDate&quot;: {
            &quot;value&quot;: &quot;2018-12-21T12:23:34.510Z&quot;
        },
        &quot;description&quot;: {
            &quot;value&quot;: &quot;&quot;
        },
        &quot;action&quot;: {
            &quot;value&quot;: 101
        },
        &quot;detail&quot;: {
            &quot;value&quot;: &quot;CREATE_METADATA_WITH_CONTENT&quot;
        },
        &quot;referredObjectId&quot;: {
            &quot;value&quot;: &quot;d3241d76-0652-4ac8-ba6d-892d719a2a6d&quot;
        },
        &quot;traceId&quot;: {
            &quot;value&quot;: &quot;b279402aa9a2073b&quot;
        },
        &quot;enaio:versionNumber&quot;: {
            &quot;value&quot;: 1
        }
    }
}</pre>
    </div>
</div>
<div>
    <p>A history entry is structured like a map, i.e. the entry consists of key-value pairs, whereby a value can also be a key-value pair.</p>
    <p>Each history entry has an <code>objectId</code> and a <code>referredObjectId</code>. <br> The <code>referredObjectId</code> is the object ID of the document (object) for which the entry was written and the <code>objectId</code> is the object ID of the entry itself.</p>
    <p>Furthermore there are <code>properties</code> like <code>createdBy</code>, <code>detail</code> or <code>versionNumber</code>, which indicate in what user context the entry was created, what happened and which version number the corresponding document has after the logged action.</p>
    <p>The time of the action (<code>creationDate</code>) and the associated trace ID (<code>traceId</code>) are also saved to ensure traceability.</p>
</div>
<h2 id="RetrievingtheHistoryEntriesofaDocument-RetrieveHistoryEntriesofaDocument">Retrieving History Entries of a Document</h2>
<p>To retrieve the entire history of a stored document (object), you send a GET request to the URL <code>/dms/objects/{objectId}/history</code> with the <code>objectId</code> (<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsHistoryByObjectIdGet?' target="_blank">"GET operation for a list of history entries by ID"</a>) endpoint).</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Retrieving History Entries of a Document</b></div>
    <div>
        <pre>String objectId = &quot;1234567890&quot;; //example-objectId
Request request = new Request.Builder()
	.header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
    .url(baseUrl + &quot;/dms/objects/&quot; + objectId + &quot;/history&quot;)
    .get()
    .build();</pre>
    </div>
</div>
<p>If you execute the request, using an OkHttpClient instance, you can display the result as a string in the command line.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Executing the Request</b></div>
    <div>
        <pre>Response response = client.newCall(request).execute();
System.out.println(response.body().string());</pre>
    </div>
</div>
<p>The returned history for a stored document (object) is a list of all history entries.</p>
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
<h2 id="RetrievingtheHistoryEntriesofaDocument-WhichHistoryEntriesAreThere?">History Entry Types</h2>
<p>For the various actions, such as import, retrieve, update, and delete, there are the following history entries:</p>
<p><strong>Import</strong></p>
<ul>
    <li>CREATE_METADATA (only metadata imported)</li>
    <li>CREATE_METADATA_WITH_CONTENT (metadata and content simultaneously imported)</li>
</ul>
<p><strong>Retrieve</strong></p>
<ul>
    <li>GET_CONTENT (only content file retrieved)</li>
    <li>GET_METADATA (only metadata retrieved)</li>
    <li>GET_PDF_RENDITION (only PDF rendition of the content file retrieved)</li>
</ul>
<p><strong>Update</strong></p>
<ul>
    <li>UPDATE_METADATA (metadata updated)</li>
    <li>UPDATE_CONTENT (content file updated)</li>
</ul>
<p><strong>Delete</strong></p>
<ul>
    <li>DELETE</li>
    <li>MARKED_FOR_DELETION</li>
</ul>
<p>If a deletion action is triggered, the document to be deleted is first marked as deleted so that it can no longer be found. Only then are metadata and content file actually deleted, and a corresponding entry is made in the history of the document.</p>