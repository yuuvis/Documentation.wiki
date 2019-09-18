<hr>
<h1 id="SchemaDefinition-Endpoints">Endpoint Overview</h1>
<p>[<a href='#EndpointTag_Schema'>Schema</a>] | [<a href='#EndpointTag_Objects'>Objects</a>] | [<a href='#EndpointTag_Renditions'>Renditions</a>] | [<a href='#EndpointTag_Versioning'>Versioning</a>]</p>
&rarr; "<a href="https://yuuvis.io/apis/endpoints/yuuvis-dms-core" target="_blank">Try it out ...</a>"
<h2 id="EndpointTag_Schema">Schema</h2>
&rarr; see also "<a href="https://github.com/yuuvis/Documentation/wiki/Schema-definition" target="_blank">Schema Definition</a>"<br><br>
        <div>
            <ul>
                <li><b>Retrieve your Schema (GET)</b><br>... returns the raw schema of the tenant (XML) belonging to you as the logged on user.</li>
                <li><b>Validate your Schema (POST)</b><br>... validates a schema and returns a list of validation error messages, if any.</li>
                <li><b>Update your Schema (POST)</b><br>... validates your schema first, before it will completely overwrite the existing one. If the schema is not valid, no update takes place.</li>
            </ul>
        </div>
<hr>
<h2 id="EndpointTag_Objects">Objects</h2>
<div>
            <ul>
                <li><b> Delete document by ID (DEL)</b><br>... deletes the document (object) that matches the given <i>objectId</i> parameter.<br>&rarr; <a href="https://yuuvis.io/how-to/delete" target="_blank">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a>
</li>
                <li><b>Delete document by ID (specified version) (DEL) </b><br>... deletes the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br>&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Delete-documents" target="_blank">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Get a list of history entries by ID (GET) </b><br>... retrieves information about the actions and modifications that have been carried out for the given document (object) - <i>objectId</i> parameter. Each action or modification is stored in a separate history entry.<br>
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Retrieve-history-entries" target="_blank">Read about Retrieving the History Entries of a Document with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Get document content by ID (GET) </b><br>... returns the original content file of the document (object) that matches the <i>objectId</i> parameter.<br>
&rarr; <a href="https://github.com/yuuvis/Documentation/wiki/Retrieve-documents" target="_blank">Read about Retrieving Documents with the yuuvis<sup>®</sup> API</a></li>
                <li><b>Get document content by ID (specified version) (GET) </b><br>XXXX Description XXXX</li>
                <li><b>Get document metadata by ID (GET) </b><br>XXXX Description XXXX</li>
                <li><b>Get document metadata by ID (specified version) (GET) </b><br>XXXX Description XXXX</li>
                <li><b>Search documents by search query (POST) </b><br>XXXX Description XXXX</li>
                <li><b>Store one or more documents (POST) </b><br>XXXX Description XXXX</li>
                <li><b>Update document content by ID (POST) </b><br>XXXX Description XXXX</li>
                <li><b>Update document metadata by ID (POST) </b><br>XXXX Description XXXX</li>
                <li><b>Validate content digest by ID (GET) </b><br>XXXX Description XXXX</li>
                <li><b>Validate content digest of specified version by ID (GET) </b><br>XXXX Description XXXX</li>
            </ul>
        </div>

<hr>
<h2 id="EndpointTag_Renditions">Renditions</h2>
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
<h2 id="EndpointTag_Versioning">Versioning</h2>
        <div>
            <ul>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
            </ul>
        </div>
<hr>
&rarr; see also "<a href="https://github.com/yuuvis/Documentation/wiki/Schema-definition" target="_blank">XXXX</a>"