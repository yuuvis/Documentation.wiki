<hr>
<h1 id="SchemaDefinition-Endpoints">Endpoint Overview</h1>
        <div>
            <ul>
                <li><a href='#EndpointTag_Schema'>"Schema" tag</a></li>
                <li><a href='#EndpointTag_Objects'>"Objects" tag</a></li>
                <li><a href='#EndpointTag_Renditions'>"Renditions" tag</a></li>
                <li><a href='#EndpointTag_Versioning'>"Versioning" tag</a></li>
            </ul>
        </div>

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
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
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