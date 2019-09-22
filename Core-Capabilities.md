<hr>
<h1 id="SchemaDefinition-Endpoints">Endpoint Overview</h1>
<p>[<a href='#EndpointTag_Schema'>Schema</a>] | [<a href='#EndpointTag_Objects'>Objects</a>] | [<a href='#EndpointTag_Renditions'>Renditions</a>] | [<a href='#EndpointTag_Versioning'>Versioning</a>] | 
&rarr; "<a href="https://yuuvis.io/apis/endpoints/yuuvis-dms-core" target="_blank">Try it out ...</a>"</p>
<h2 id="EndpointTag_Schema">Schema  <a href="https://github.com/yuuvis/Documentation/wiki/Core-Capabilities#endpoint-overview">&uarr;</a></h2>
&rarr; Read about "<a href="https://github.com/yuuvis/Documentation/wiki/Schema-definition" target="_blank">Schema Definition</a>"<br><br>
<table>
            <tr>
              <th>endpoint</th>
              <th>description</th>
            </tr>
            <tr>
              <td>GET | Retrieve your Schema</td>
              <td>... returns the raw schema of the tenant (XML) belonging to you as the logged on user</td>
            </tr>
            <tr>
              <td>POST | Validate your Schema</td>
              <td>... validates a schema and returns a list of validation error messages, if any</td>
            </tr>
            <tr>
              <td>POST | Update your Schema</td>
              <td>... validates your schema first, before it will completely overwrites the existing one. If the schema is not valid, no update takes place</td>
            </tr>
</table>
<hr>
<h2 id="EndpointTag_Objects">Objects <a href="https://github.com/yuuvis/Documentation/wiki/Core-Capabilities#endpoint-overview">&uarr;</a></h2>
<div>
            <ul>
                <li><b> Delete document by ID (DEL)</b><br>... deletes the document (object) that matches the given <i>objectId</i> parameter.<br>&rarr; <a href="https://yuuvis.io/how-to/delete" target="_blank">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a>
</li>
                <li><b>Delete document by ID (specified version) (DEL) </b><br>... deletes the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br>&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Delete-documents" target="_blank">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Get a list of history entries by ID (GET) </b><br>... retrieves information about the actions and modifications that have been carried out for the given document (object) - <i>objectId</i> parameter. Each action or modification is stored in a separate history entry.<br>
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Retrieve-history-entries" target="_blank">Read about Retrieving the History Entries of a Document with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Get document content by ID (GET) </b><br>... returns the original content file of the document (object) that matches the <i>objectId</i> parameter.<br>
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Retrieve-documents" target="_blank">Read about Retrieving Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Get document content by ID (specified version) (GET) </b><br>... returns the content of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</li>
                <li><b>Get document metadata by ID (GET) </b><br>... returns the metadata related to the document (object) that matches the <i>objectId</i> parameter.</li>
                <li><b>Get document metadata by ID (specified version) (GET) </b><br>... returns the metadata of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</li>
                <li><b>Search documents by search query (POST) </b><br>... requires a JSON body containing your search query.<br>The search parameters <i>skipCount</i> and <i>maxItems</i> allow paging for search queries, whereby <i>maxItems</i> defines the maximum number of entries in the hit list and <i>skipCount</i> the maximum number of entries to be skipped.<br>
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Query-language" target="_blank">Learn about the yuuvis<sup>®</sup> CMIS-Based Query Language</a></li>
                <li><b>Store one or more documents (POST) </b><br>... requires a multipart body with a metadata parameter as well as a binary content parameter.<br>
Save your metadata as file (e.g. metadata.json) and use it for the <i>data</i> parameter. For the binary content, the <i>cid_63apple</i> parameter, you can use any file you'd like to store. If the request is successful, the metadata of the previously stored document will be returned in JSON format.<br>
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Import-and-store" target="_blank">Read about Storing Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Update document content by ID (POST) </b><br>... updates the content file of the document (object) that matches the <i>objectId</i> parameter.<br>You can name the content by passing the file name over to the <i>Content-Disposition</i> header.<br> 
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Update-documents" target="_blank">Read about Updating Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Update document metadata by ID (POST) </b><br>... updates the metadata of the document (object) that matches the <i>objectId</i> parameter.<br>To update the metadata send the request with the new metadata as request body and the ID of the document (object) as <i>objectId</i>. If one of the properties is missing in the new metadata, it will be removed from the document (object).<br> 
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Update-documents" target="_blank">Read about Updating Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Validate content digest by ID (GET) </b><br>... validates the content digest for a stored document. Send a request with the <i>objectId</i> which generates a new content digest based on the currently stored document. This newly generated content digest is compared with the formerly generated and stored one.<br>
For already imported documents, using the <b>"Store one or more documents</b> endpoint, a content digest is automatically generated and stored (<a href="https://tools.ietf.org/html/rfc6234" target="_blank">Secure Hash Algorythm, SHA256</a>)<br></li>
                <li><b>Validate content digest of specified version by ID (GET) </b><br>... validates the content digest of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</li>
            </ul>
        </div>
<hr>
<h2 id="EndpointTag_Renditions">Renditions <a href="https://github.com/yuuvis/Documentation/wiki/Core-Capabilities#endpoint-overview">&uarr;</a></h2>
&rarr; see also "<a href="https://github.com/yuuvis/Documentation/wiki/Rendition-requests" target="_blank">What are Rendition Requests?</a>"<br><br>
        <div>
            <ul>
                <li><b>Get extraction rendition (GET)</b><br>... extracts and returns all metadata from the document (object) that matches the objectId parameter.</li>
                <li><b>Get image rendition (GET)</b><br>... generates and returns a PNG file of the content's first page of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</li>
                <li><b>Get image rendition (specified version) (GET)</b><br>... generates and returns a PNG file of the content's first page of version matching the versionNr of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</li>
                <li><b>Get PDF rendition (GET)</b><br>... generates and returns a PDF rendition of the content of the document (object) that matches the objectId parameter.</li>
                <li><b>Get PDF rendition (specified version) (GET)</b><br>... generates and returns a PDF rendition of the content version matching the versionNr of the document (object) that matches the objectId parameter.</li>
                <li><b>Get text rendition (GET)</b><br>... generates and returns a text rendition of the content of the document (object) that matches the objectId parameter.</li>
                <li><b>Get text rendition (specified version) (GET)</b><br>... generates and returns a text rendition of the content version matching the versionNr parameter of the document (object) that matches the objectId parameter.</li>
            </ul>
        </div>
<hr>
<h2 id="EndpointTag_Versioning">Versioning <a href="https://github.com/yuuvis/Documentation/wiki/Core-Capabilities#endpoint-overview">&uarr;</a></h2>
        <div>
            <ul>
                <li><b>Delete document by ID (specified version) (DEL) </b><br>... deletes the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br>&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Delete-documents" target="_blank">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Get document content by ID (specified version) (GET) </b><br>... returns the content of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</li>
                <li><b>Get document metadata by ID (specified version) (GET) </b><br>... returns the metadata of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</li>
                <li><b>Get image rendition (specified version) (GET)</b><br>... generates and returns a PNG file of the content's first page of version matching the versionNr of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</li>
                <li><b>Get PDF rendition (specified version) (GET)</b><br>... generates and returns a PDF rendition of the content version matching the versionNr of the document (object) that matches the objectId parameter.</li>
                <li><b>Get text rendition (specified version) (GET)</b><br>... generates and returns a text rendition of the content version matching the versionNr parameter of the document (object) that matches the objectId parameter.</li>
                <li><b>Validate content digest of specified version by ID (GET) </b><br>... validates the content digest of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</li>
            </ul>
        </div>
<hr>