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
        <div>
            <ul>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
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
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
                <li>XXX (GET)</a><br>XXXX Description XXXX</li>
            </ul>
        </div>
<hr>
<h2 id="EndpointTag_Renditions">Renditions</h2>
        <div>
            <ul>
                <li>Get extraction rendition (GET)<br>The "Get extraction rendition" endpoint extracts and returns all metadata from the document (object) that matches the objectId parameter.</li>
                <li>Get image rendition (GET)<br>The "Get image rendition" endpoint generates and returns a PNG file of the content's first page of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</li>
                <li>Get image rendition (specified version) (GET)<br>The "Get image rendition (specified version)" endpoint generates and returns a PNG file of the content's first page of version matching the versionNr of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</li>
                <li>Get PDF rendition (GET)<br>The "Get PDF rendition" endpoint generates and returns a PDF rendition of the content of the document (object) that matches the objectId parameter. Note that the PDF file cannot be displayed using the Azure portal. Please use another tool, such as Postman, to download the PDF rendition file.</li>
                <li>Get PDF rendition (specified version) (GET)<br>The "Get PDF rendition (specified version)" endpoint generates and returns a PDF rendition of the content version matching the versionNr of the document (object) that matches the objectId parameter. Note that the PDF file cannot be displayed using the Azure portal. Please use another tool, such as Postman, to download the PDF rendition file.</li>
                <li>Get text rendition (GET)<br>The "Get text rendition" endpoint generates and returns a text rendition of the content of the document (object) that matches the objectId parameter.</li>
                <li>Get text rendition (specified version) (GET)<br>The "Get text rendition (specified version)" endpoint generates and returns a text rendition of the content version matching the versionNr parameter of the document (object) that matches the objectId parameter.</li>
            </ul>
        </div>
&rarr; see also "<a href="https://github.com/yuuvis/Documentation/wiki/Rendition-requests" target="_blank">What are Rendition Requests?</a>"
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