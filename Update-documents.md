<h1>How to Update Documents ....</h1>
<p>(<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsContentsFileByObjectIdPost?' target="_blank">yuuvis® API, POST update document content by ID
</a> | <a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsByObjectIdPost?' target="_blank">POST update document metadata by ID</a>)</p>
<p>This "How to" describes how to update documents (objects) in your schema using yuuvis<sup>®</sup> API operations.</p>
<div>
    <div>
        <p><b>Getting Ready</b></p>
        <ul>
        <li>Do you have your <a href="https://yuuvis.io/how-to/buildtool" target="_blank">Build tool</a>?</li>
        <li>Have you configured your client for <a href="https://yuuvis.io/how-to/requests" target="_blank">HTTP requests</a>?</li>
		<li>Do you have permission to read and delete documents (objects)? Check your subscription.</li>
		<li>Check out our <a class="external-link" href="https://github.com/yuuvis" rel="nofollow" target="_blank">Git repository</a>.</li>
    </ul>
    </div>
    <p id="UpdatingDocumentsviaCoreAPI-TableofContents"><b>Table of Contents</b></p>
    <div>
        <ul>
            <li><a href='#UpdatingDocumentsviaCoreAPI-UpdatingDocuments'>Updating Documents</a>
                <ul>
                    <li><a href='#UpdatingDocumentsviaCoreAPI-UpdateMetadata'>Updatíng Metadata</a></li>
                    <li><a href='#UpdatingDocumentsviaCoreAPI-UpdateContent'>Updating Content</a></li>
                </ul>
            </li>
            <li><a href='#UpdatingDocumentsviaCoreAPI-Versioningversioning'>Versioning</a>
                <ul>
                    <li><a href='#UpdatingDocumentsviaCoreAPI-RetrieveVersionRelatedMetadata'>Retrieving Version Related Metadata</a></li>
                    <li><a href='#UpdatingDocumentsviaCoreAPI-RetrieveVersionRelatedContent'>Retrieving Version Related Content</a></li>
                </ul>
            </li>
        </ul>
    </div>
</div>
<h2 class="auto-cursor-target" id="UpdatingDocumentsviaCoreAPI-UpdatingDocuments">Updating Documents</h2>
<h3 id="UpdatingDocumentsviaCoreAPI-UpdateMetadata">Updating Metadata</h3>
<p>To update the metadata of a stored document (object), you send a POST request to the URL <code>/dms/objects/{objectId}</code> with the new metadata values in its body (<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsByObjectIdPost?' target="_blank">"POST update document metadata by ID"</a> endpoint.) Note that instead of using a multipart body, the new metadata is passed to the body as a string and designated as media type JSON.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Updating Metadata</b></div>
    <div>
        <pre>Request updateMetadataRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;/dms/objects/&quot; + objectId)
        .post(RequestBody.create(MediaType.parse(&quot;application/json; charset=utf-8&quot;),
			new File(&quot;./src/main/resources/metaData2.json&quot;)))
        .build();</pre>
    </div>
</div>
<p>The response returns the full, modified metadata with a new version number.</p>
<p><b>Important</b><br>
Most of the system properties cannot be updated or are updated automatically. If the new metadata contains these properties, their values must match the values of the current version. Hence you can retrieve the current metadata using the <b>"GET document metadata by ID"</b> endpoint first, to use the result. Edit some properties and post it again using this endpoint.</p>

<h3 id="UpdatingDocumentsviaCoreAPI-UpdateContent">Updating Content</h3>
<p>To update the content file of a stored document (object), you send a POST request to the URL <code>/dms/objects/{objectId}/contents/file</code> with the new content file in its body (<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsContentsFileByObjectIdPost?' target="_blank">"POST update document content by ID"</a> endpoint). Specify the file name of the content file via the <i>Content-Disposition</i> header.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Updating Content</b></div>
    <div>
        <pre>Request updateContentRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .header(&quot;Content-Disposition&quot;, &quot;attachment; filename=\&quot;test2.txt\&quot;&quot;)
        .url(baseUrl + &quot;/dms/objects/&quot; + objectId + &quot;/contents/file&quot;)
        .post(RequestBody.create(MediaType.parse(&quot;text/plain; charset=utf-8&quot;), 
			new File(&quot;./src/main/resources/test2.txt&quot;)))
        .build();</pre>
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
<th>422</th>
<th>Invalid Request Body</th>
</tr>
</table>
<h2 id="UpdatingDocumentsviaCoreAPI-Versioningversioning">Versioning<span id="UpdatingDocumentsviaCoreAPI-versioning"></span></h2>
<p>Each time you update either the content file or the metadata of a stored document (object), a new version is created. The endpoints for fetching metadata (<code>/dms/objects/{objectId}</code>) or content files (<code>/dms/objects/{objectId}/contents/file</code>) always return the current version. Check out the following options to get a content file or metadata related to an older version.</p>
<h3 id="UpdatingDocumentsviaCoreAPI-RetrieveVersionRelatedMetadata">Retrieving Version Related Metadata</h3>
<p>To retrieve  metadata of a version, you send a GET request to the URL <code>/dms/objects/{objectId}/versions/{versionNr}</code> (<a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/get-specified-version?" target="blank">"Get document metadata by ID (specified version)"</a> endpoint). The <i>versionNr</i> for each object starts at 1 and is incremented with each update.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Get Metadata of Version 1</b></div>
    <div>
        <pre>Request versionMetadataRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl+ &quot;/dms/objects/&quot; + objectId + &quot;/versions/1&quot;)
        .get().build();</pre>
    </div>
</div>
<h3 id="UpdatingDocumentsviaCoreAPI-RetrieveVersionRelatedContent">Retrieving Version Related Content</h3>
<p>To retrieve the content file of a version, you send a GET request to the URL <code> /dms/objects/{objectId}/versions/{versionNr}/contents/file</code> (<a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/get-specified-version-content?" target="blank">"Get document content by ID (specified version)"</a> endpoint.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Get Content File of Version 2</b></div>
    <div>
        <pre>Request versionContentRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl+ &quot;/dms/objects/&quot; + objectId + &quot;/versions/2/contents/file&quot;)
        .get().build();</pre>
    </div>
</div>