<h1>How to deal with Compound Documents ...</h1>
<p>This tutorial is about compound documents and how they are supported by the yuuvis® API.</p>
<div>
    <div>
        <b><p>Getting Ready</p></b>
        <ul>
            <li><a href="https://yuuvis.io/how-to/buildtool" target="_blank">Build tool</a> project</li>
            <li><a href="https://yuuvis.io/how-to/requests" target="_blank">HTTP request</a> for your client</li>
			<li>Check out the complete code sample in our <a href="https://git.optimal-systems.org/luedemann/redcloudtutorial/tree/develop/CompoundDocument-tutorial" rel="nofollow" target="_blank">Git repository</a>.</li>
            <li>Permission to at least read documents (objects). Please check out your subscription for further details.</li>
        </ul>
    </div>
     <div class="columnMacro">
        <b><p>Table of contents</p></b>       
                    <div>
                        <ul>
                            <li><a href='#CompoundDocuments-Introduction'>Introduction</a></li>
                            <li><a href='#CompoundDocuments-StructureofaCompoundDocument'>Structure of a Compound Document</a>
                                <ul>
                                    <li><a href='#CompoundDocuments-CreatingtheContent'>Creating the Content</a></li>
                                    <li><a href='#CompoundDocuments-CreatingtheMetadata'>Creating the Metadata</a></li>
                                </ul>
                            </li>
                            <li><a href='#CompoundDocuments-ImportingCompoundDocuments'>Importing Compound Documents</a></li>
                            <li><a href='#CompoundDocuments-ImportingLargeCompoundDocuments'>Importing Large Compound Documents</a></li>
                            <li><a href='#CompoundDocuments-DeletingCompoundDocuments'>Deleting Compound Documents</a></li>
                                <ul>
                                    <li><a href='#CompoundDocuments-CoreAPIAuthentication'>Core API Authentication</a></li>
                                </ul>
                            </li>
                        </ul>
					</div>
<h2 id="CompoundDocuments-Introduction">Introduction</h2>
<p>Compound documents are in principle combinations of the binary coding of several individual documents, which can be translated back into the individual documents by means of the intervals (ranges) in which the binary content of individual documents can be found. In this tutorial, a short Java application will be created that will form a simple example compound document and demonstrate the import of these documents. </p>
<h2 id="CompoundDocuments-StructureofaCompoundDocument">Structure of a Compound Document</h2>
<p>Compound documents, like all documents in redline cloud, consist of content and the associated metadata. The content of a compound document consists of the binary content of the documents contained in the compound document, which we will call subdocuments for the sake of simplicity. To ease the retrieval of the individual subdocuments, an additional set of metadata for each subdocument is imported, each with reference to the specific intervals (ranges) of byte indices denoting the location of the content of the subdocument in its respective compound document. In order to learn how to construct a compound document, we must therefore take a look at both the structure of the binary content and the structure of the metadata.</p>
<h3 id="CompoundDocuments-CreatingtheContent">Creating the Content</h3>
<p>To compose the content of the compound document, we first need the binary content of each subdocument. <code>FileUtils.readFileToByteArray
(File file)</code> allows you to convert the contents of a file into a <code>ByteArray </code>(transforming it into binary code) that can then be written into our compound document file, or rather its <code>FileOutputStream</code> representation. During that process it's important to save the intervals (ranges) denoting the position of the written <code>ByteArray</code>(s) within the compound document file for each subdocuments' content. To do this, set an auxiliary variable <code>offset</code> to 0 at the beginning of the compound document creation process. For each subdocument added to the compound document, increase <code>offset </code>by the length of the subdocuments' content <code>ByteArray</code>, saving a tuple of the previous and new <code>offset</code> value as the range for the subdocument. That tuple will then be written into the <code>ContentStream</code> object of the subdocuments' metadata.</p>
<p>In the following Java code, the content of a compound document is assembled from three simple text files.</p>
<div class="code panel pdl" style="border-width: 1px;">
    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Building Content of a Compound Document</b></div>
    <div class="codeContent panelContent pdl">
        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence">//read ByteArrays from text files
byte[] document1BA = FileUtils.readFileToByteArray(new File(&quot;./src/main/resources/test.txt&quot;));
byte[] document2BA = FileUtils.readFileToByteArray(new File(&quot;./src/main/resources/test1.txt&quot;));
byte[] document3BA = FileUtils.readFileToByteArray(new File(&quot;./src/main/resources/test2.txt&quot;));

//generate file for compound document content
File compoundFile = File.createTempFile(&quot;compound&quot;, &quot;.bin&quot;);
OutputStream bos = new BufferedOutputStream(new FileOutputStream(compoundFile));

//partial document = Teildokument
String[] ranges = new String[3];                     //Byte ranges of the partial documents in the compound document
String[] partialNames = new String[3];        //Names of the partial documents

//write partial document bytestreams into binary compound file
long offset = 0;
long document1BAlength = document1BA.length;
String range1 = offset + &quot;-&quot; + (offset + document1BAlength - 1);
bos.write(document1BA);
ranges[0] = range1;
partialNames[0] = &quot;test.txt&quot;;

offset += document1BAlength;
long document2BAlength = document2BA.length;
String range2 = offset + &quot;-&quot; + (offset + document2BAlength - 1);
bos.write(document2BA);
ranges[1] = range2;
partialNames[1] = &quot;test1.txt&quot;;

offset += document2BAlength;
long document3BAlength = document3BA.length;
String range3 = (offset) + &quot;-&quot; + (offset + document3BAlength - 1);
bos.write(document3BA);
ranges[2] = range3;
partialNames[2] = &quot;test2.txt&quot;;

IOUtils.closeQuietly(bos);</pre>
    </div>
</div>
<h3 id="CompoundDocuments-CreatingtheMetadata">Creating the Metadata</h3>
<p>Once the creation of the compound documents' content is complete, the corresponding metadata for the compound document and its subdocuments has to be generated for the import. The metadata of a compound document itself is no different from the metadata of any regular document - it consists of <code>properties</code> and a <code>contentStreams</code> object pointing to the binary file. The subdocuments, if they are to be imported together with the compound document, copy the <code>contentStreams</code> object of the compound document and add an attribute &quot;<code>range</code>&quot; to it, in which they enter the byte-digit interval recorded during content creation. </p>
<div class="code panel pdl" style="border-width: 1px;">
    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Compound Documents and Subdocuments</b></div>
    <div class="codeContent panelContent pdl">
        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence">{
    &quot;objects&quot;: [
        {
            &quot;contentStreams&quot;: [
                {
                    &quot;fileName&quot;: &quot;./compound.bin&quot;,
                    &quot;mimeType&quot;: &quot;application/octet-stream&quot;,
                    &quot;cid&quot;: &quot;cid_63apple&quot;
                }
            ],
            &quot;properties&quot;: {
                &quot;enaio:objectTypeId&quot;: {
                    &quot;value&quot;: &quot;document&quot;
                },
                &quot;name&quot;: {
                    &quot;value&quot;: &quot;testCompound&quot;
                }
            }
        },
        {
            &quot;contentStreams&quot;: [
                {
                    &quot;fileName&quot;: &quot;./compound.bin&quot;,
                    &quot;range&quot;: &quot;0-1244&quot;,
                    &quot;mimeType&quot;: &quot;text/plain&quot;,
                    &quot;cid&quot;: &quot;cid_63apple&quot;
                }
            ],
            &quot;properties&quot;: {
                &quot;enaio:objectTypeId&quot;: {
                    &quot;value&quot;: &quot;document&quot;
                },
                &quot;name&quot;: {
                    &quot;value&quot;: &quot;test.txt&quot;
                }
            }
        },
        {
            &quot;contentStreams&quot;: [
                {
                    &quot;fileName&quot;: &quot;./compound.bin&quot;,
                    &quot;range&quot;: &quot;1245-2516&quot;,
                    &quot;mimeType&quot;: &quot;text/plain&quot;,
                    &quot;cid&quot;: &quot;cid_63apple&quot;
                }
            ],
            &quot;properties&quot;: {
                &quot;enaio:objectTypeId&quot;: {
                    &quot;value&quot;: &quot;document&quot;
                },
                &quot;name&quot;: {
                    &quot;value&quot;: &quot;test1.txt&quot;
                }
            }
        }
    ]
}</pre>
    </div>
</div>
<p>If subdocuments are to be imported later, the <code>contentStreams</code> object in the subdocument’s metadata comprises the <code>contentStreamId</code> and <code>repositoryId</code> from the DMS API response of the import of the compound document, the &quot;mimeType&quot; attribute befitting that subdocument and the same &quot;<code>range</code>&quot; attribute as with the concurrent import.</p>
<div class="code panel pdl" style="border-width: 1px;">
    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Metadata for Subsequent Import of Subdocuments</b></div>
    <div class="codeContent panelContent pdl">
        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence">{
    &quot;objects&quot;: [
        {
            &quot;contentStreams&quot;: [
                {
                    &quot;contentStreamId&quot;: &quot;8FF6DBAE-1969-11E9-83A4-DFA1C5E44BD0&quot;,
                    &quot;repositoryId&quot;: &quot;repo242&quot;,
                    &quot;range&quot;: &quot;2517-3811&quot;,
                    &quot;mimeType&quot;: &quot;text/plain&quot;
                }
            ],
            &quot;properties&quot;: {
                &quot;enaio:objectTypeId&quot;: {
                    &quot;value&quot;: &quot;document&quot;
                },
                &quot;name&quot;: {
                    &quot;value&quot;: &quot;test2.txt&quot;
                }
            }
        }
    ]
}</pre>
    </div>
</div>
<h2 id="CompoundDocuments-ImportingCompoundDocuments">Importing Compound Documents</h2>
<p>Importing a compound document with the DMS API works in the same way as <a href="Importing-Documents-via-Core-API_20744884.html">regular imports</a> via POST of a multipart body with metadata and content to the endpoint <code>/api/dms/objects</code>.</p>
<div class="code panel pdl" style="border-width: 1px;">
    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Importing a Compound Document</b></div>
    <div class="codeContent panelContent pdl">
        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence">RequestBody compoundImportRequestBody = new MultipartBody.Builder()
        .setType(MultipartBody.FORM)
        .addFormDataPart(&quot;data&quot;, &quot;metaData.json&quot;, RequestBody.create(JSON, compoundImportJsonString))
        .addFormDataPart(&quot;cid_63apple&quot;, &quot;compound.bin&quot;, RequestBody.create(OCTETSTREAM, compoundFile))
        .build();

Request compoundImportRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;objects&quot;)
        .post(compoundImportRequestBody)
        .build();

Response compoundImportResponse = client.newCall(compoundImportRequest).execute();</pre>
    </div>
</div>
<h2 id="CompoundDocuments-ImportingLargeCompoundDocuments">Importing Large Compound Documents</h2>
<p>Importing very large compound documents (5000+ subdocuments) can overload the Core API and cause some of the import operations to fail. Therefore, it is recommended to stage the import of such compound documents in several episodes: First, import the compound document itself as a single document and the <code>contentStreamID</code> and <code>repositoryId</code> are extracted from the response. From there, import the metadata of all subdocuments subsequently in a series of batch imports that limit the amount of subdocuments per import to less than 5000 to avoid overloading. </p>
<p>When subsequently importing subdocuments, please note that the metadata must be sent in a multipart body when importing the subdocuments, even if this multipart body consists of only one part. </p>
<div class="code panel pdl" style="border-width: 1px;">
    <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Subsequent Import of a Subdocument</b></div>
    <div class="codeContent panelContent pdl">
        <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence">RequestBody postPartialDocumentImportRequestBody = new MultipartBody.Builder()
        .setType(MultipartBody.FORM)
        .addFormDataPart(&quot;data&quot;, &quot;metaData.json&quot;, RequestBody.create(JSON, postPartialDocumentImportJsonString))
        .build();

Request postPartialDocumentImportRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;objects&quot;)
        .post(postPartialDocumentImportRequestBody)
        .build();

Response postPartialDocumentImportResponse = client.newCall(postPartialDocumentImportRequest).execute();</pre>
    </div>
</div>
<h2 id="CompoundDocuments-DeletingCompoundDocuments">Deleting Compound Documents</h2>
<p>Compound documents consist of one content document and several subdocuments that reference the content document through a content stream and one or more content ranges. When deleting these documents, it is generally avoided to remove any underlying content that may underlie other subdocuments. The subdocuments can be deleted as required, but the content remains accessible (unlike normal documents). </p>