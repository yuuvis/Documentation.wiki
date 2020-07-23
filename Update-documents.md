<h1>How to Update Documents</h1>
<p id="top">&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">Try it out - API Component "YADB"</a><br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
<hr/>
<p>This "How to" describes how to update documents (objects) in your schema using yuuvis<sup>®</sup> Ultimate operations.</p>
    <div>
        <ul>
            <li><a href='#UpdatingDocumentsviaCoreAPI-UpdatingDocuments'>Updating Documents</a>
                <ul>
                    <li><a href='#UpdatingDocumentsviaCoreAPI-UpdateMetadata'>Updating Metadata</a></li>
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
<h2 class="auto-cursor-target" id="UpdatingDocumentsviaCoreAPI-UpdatingDocuments">Updating Documents <a href="#top">&uarr;</a></h2>
<h3 id="UpdatingDocumentsviaCoreAPI-UpdateMetadata">Updating Metadata <a href="#top">&uarr;</a></h3>
<p>To update the metadata of a stored document (object), you can choose from two endpoints yuuvis offers for that purpose, one using the PATCH and the other using the POST method. The POST method is a complete update and thus requires a complete set of the values of all non-system properties, while the PATCH method allows you to update the values of individual properties of a metadata set while leaving other values unchanged. Typically, you perform a GET before updating via POST, while PATCH can be used to change a value without further knowledge of the other properties.
<p>The syntax for POST and PATCH is the same.</p>
<p>For a partial update of an object's metadata, you send a PATCH request to the URL <code>/dms-core/objects/{objectId}</code> with the new metadata values in its body (<a href='https://developer.yuuvis.com/Apis/Endpoints/dms-core-api'>"PATCH update document metadata by ID"</a> endpoint.)</p>
<p>For a complete update of an object's metadata, you send a POST request to the URL <code>/dms-core/objects/{objectId}</code> with the new metadata values in its body (<a href='https://developer.yuuvis.com/Apis/Endpoints/dms-core-api'>"POST update document metadata by ID"</a> endpoint.)</p>
<p>Note that instead of using a multipart body, the new metadata is passed to the body as a string and specified as JSON media type.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Updating Metadata</b></div>
    <div>
        <pre>Request updateMetadataRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;/dms-core/objects/&quot; + objectId)
        .post(RequestBody.create(MediaType.parse(&quot;application/json; charset=utf-8&quot;),
			new File(&quot;./src/main/resources/metaData2.json&quot;)))
        .build();</pre>
    </div>
</div>
<p>The response returns the full, modified metadata with a new version number.</p>
<b>Note</b></br>
<p>Most of the system properties cannot be updated or are updated automatically. If the new metadata contains these properties, their values must match the values of the current version.</p>

<h3 id="UpdatingDocumentsviaCoreAPI-UpdateContent">Updating Content <a href="#top">&uarr;</a></h3>
<p>To update the content file of a stored document (object), you send a POST request to the URL <code>/dms-core/objects/{objectId}/contents/file</code> with the new content file in its body (<a href='https://developer.yuuvis.com/Apis/Endpoints/dms-core-api'>"POST update document content by ID"</a> endpoint). Specify the file name of the content file via the <i>Content-Disposition</i> header.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Updating Content</b></div>
    <div>
        <pre>Request updateContentRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .header(&quot;Content-Disposition&quot;, &quot;attachment; filename=\&quot;test2.txt\&quot;&quot;)
        .url(baseUrl + &quot;/dms-core/objects/&quot; + objectId + &quot;/contents/file&quot;)
        .post(RequestBody.create(MediaType.parse(&quot;text/plain; charset=utf-8&quot;), 
			new File(&quot;./src/main/resources/test2.txt&quot;)))
        .build();</pre>
    </div>
</div>
<p><b>Responses</b></p>
<table>
<tr>
<th>Status Code</th>
<th>Meaning</th>
</tr>
<tr>
<td>200</td>
<td>OK</td>
</tr>
<tr>
<td>401</td>
<td>Unauthorized</td>
</tr>
<tr>
<td>422</td>
<td>Invalid Request Body</td>
</tr>
</table>
<h2 id="UpdatingDocumentsviaCoreAPI-Versioningversioning">Versioning <a href="#top">&uarr;</a></h2>
<p>Each time you update either the content file or the metadata of a stored document (object), a new version is created. The endpoints for fetching metadata (<code>/dms-core/objects/{objectId}</code>) or content files (<code>/dms-core/objects/{objectId}/contents/file</code>) always return the current version. Check out the following options to get a content file or metadata related to an older version.</p>
<h3 id="UpdatingDocumentsviaCoreAPI-RetrieveVersionRelatedMetadata">Retrieving Version Related Metadata <a href="#top">&uarr;</a></h3>
<p>To retrieve  metadata of a version, you send a GET request to the URL <code>/dms-core/objects/{objectId}/versions/{versionNr}</code> (<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">"Get document metadata by ID (specified version)"</a> endpoint). The <i>versionNr</i> for each object starts at 1 and is incremented with each update.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Get Metadata of Version 1</b></div>
    <div>
        <pre>Request versionMetadataRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl+ &quot;/dms/objects/&quot; + objectId + &quot;/versions/1&quot;)
        .get().build();</pre>
    </div>
</div>
<h3 id="UpdatingDocumentsviaCoreAPI-RetrieveVersionRelatedContent">Retrieving Version Related Content <a href="#top">&uarr;</a></h3>
<p>To retrieve the content file of a version, you send a GET request to the URL <code> /dms-core/objects/{objectId}/versions/{versionNr}/contents/file</code> (<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">"Get document content by ID (specified version)"</a> endpoint.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;"><b>Get Content File of Version 2</b></div>
    <div>
        <pre>Request versionContentRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl+ &quot;/dms-core/objects/&quot; + objectId + &quot;/versions/2/contents/file&quot;)
        .get().build();</pre>
    </div>
</div>