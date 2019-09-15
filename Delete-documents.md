<h1>How to Delete Documents ...</h1>
<p>(<a href='https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsByObjectIdDelete?' target="_blank">yuuvis API, DELETE operation</a>)</p>
<p>This "How to" describes how to delete documents using yuuvis<sup>®</sup> API. This action requires basic knowledge of <a href="https://yuuvis.io/how-to/import">import and store documents</a> using the yuuvis<sup>®</sup> API.</p>
    <div>
      <b><p id="DeletingDocumentsviaCoreAPI-Requirements">Getting Ready</p></b>
      <ul>
        <li>Do you have your <a href="https://yuuvis.io/how-to/buildtool" target="_blank">Build tool</a>?</li>
        <li>Have you configured your client for <a href="https://yuuvis.io/how-to/requests" target="_blank">HTTP requests</a>?</li>
		<li>Do you have permission to read and delete documents (objects)? Check your subscription.</li>
		<!-- <li>We currently work on a complete code sample in our Git repository ...</li> -->
		<li>Check out our <a class="external-link" href="https://github.com/yuuvis" rel="nofollow" target="_blank">Git repository</a>.</li>
    </ul>
   </div>
   <div> 
<b><p id="DeletingDocumentsviaCoreAPI-TableofContents">Table of Contents</p></b>
      <div>
         <ul>
            <li><a href='#DeletingDocumentsviaCoreAPI-DeleteaDocument'>Deleting a Document</a></li>
            <li><a href='#DeletingDocumentsviaCoreAPI-DeleteaVersionofaDocument'>Deleting a Version of a Document</a></li>
            <li><a href='#DeletingDocumentsviaCoreAPI-DeleteaReferencingDocument'>Deleting a Link Document</a></li>
            <li><a href='#DeletingDocumentsviaCoreAPI-DeleteCompoundDocuments'>Deleting Compound Documents</a></li>
         </ul>
      </div>
   <div>

<hr>
<h2 id="DeletingDocumentsviaCoreAPI-DeleteaDocument">Deleting a Document</h2>
<p>To delete a document from the system, you send a DELETE request to the URL <code>/dms/objects/{objectId}</code> using the corresponding <i>objectId</i> (<a href= "https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsByObjectIdDelete?", target="_blank">"Delete document by ID"</a> endpoint). <br> Your request will delete the index data record and, if present, the content file itself.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Deleting a Document</b></div>
   <div>
      <pre>Request deleteRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;/dms/objects/&quot; + objectId)
        .delete().build()</pre>
   </div>
</div>
<!-- The following endpoints are not provided with the yuuvis API  yet ... -->
<h2 id="DeletingDocumentsviaCoreAPI-DeleteaVersionofaDocument">Deleting a Version of a Document</h2>
<p>To delete a version of a document from the system, you send a DELETE request to the URL <code>/dms/objects/{objectId}/versions/{versionNr}</code> using the corresponding <i>objectId</i> as well as the <i>versionNr</i>. <br> The used version number must exist for the document (object). Note that if the version number indicates the current version of the document, the entire document - including all its versions - will be deleted.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Deleting a Version of a Document</b></div>
   <div>
      <pre> Request deleteVersionRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;objects/&quot;+objectId+&quot;/versions/1&quot;)
        .delete().build();
Response deleteVersionResponse = client.newCall(deleteVersionRequest).execute();</pre>
   </div>
</div>
<h2 id="DeletingDocumentsviaCoreAPI-DeleteaReferencingDocument">Deleting a Link Document</h2>
<p>Stored documents (objects) usually consist of the content file and the index data record. During the import you can also create so called link document: the <code>contentStreams</code> object refers to existing content in the system. Thus it just refers to an already stored content file but has its own index data record.</p> 
<p>Note that if you delete such a link document (object) the corresponding content file is deleted in the entire system and is also no longer available for the originally imported document.</p>
<!-- <h2 id="DeletingDocumentsviaCoreAPI-DeleteCompoundDocuments">Deleting Compound Documents</h2>
<p>For deleting compound documents please refer to <a href="https://yuuvis.io/how-to/import/compound">"Compound Documents ..."</a></span>. It describes what compound documents are and what to consider when deleting compound documents.</p> -->
<div>
<div>