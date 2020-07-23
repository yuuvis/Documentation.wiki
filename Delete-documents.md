<h1>How to Delete Documents</h1>
<p id="top">&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">Try it out - API Component "YADB"</a>"<br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
<hr/>
<p>This "How to" describes how to delete documents using yuuvis<sup>®</sup> Ultimate. This action requires basic knowledge of <a href="./Import-and-store">import and store documents</a> using yuuvis<sup>®</sup> Ultimate.</p>
<div>
   <div>
      <ul>
         <li><a href='#DeletingDocumentsviaCoreAPI-DeleteaDocument'>Deleting a Document</a></li>
         <li><a href='#DeletingDocumentsviaCoreAPI-DeleteaVersionofaDocument'>Deleting a Version of a Document</a></li>
         <li><a href='#DeletingDocumentsviaCoreAPI-DeleteaReferencingDocument'>Deleting a Link Document</a></li>
         <li><a href='#DeletingDocumentsviaCoreAPI-DeleteCompoundDocuments'>Deleting a Compound Document</a></li>
      </ul>
   </div>
</div>
<hr/>
<h2 id="DeletingDocumentsviaCoreAPI-DeleteaDocument">Deleting a Document <a href="#top">&uarr;</a></h2>
<p>To delete a document from the system, you send a DELETE request to the URL <code>/dms-core/objects/{objectId}</code> using the corresponding <i>objectId</i> (<a href= "https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">"Delete document by ID"</a> endpoint). <br/> Your request will delete the metadata record and, if present, the content file itself.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Deleting a Document</b></div>
   <div>
      <pre>Request deleteRequest = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;/dms-core/objects/&quot; + objectId)
        .delete().build()</pre>
   </div>
</div>
<h3 id="deleteResponseCodes">Response Codes <a href="#top">&uarr;</a></h3>
<table>
   <tr>
      <th>Status Code</th>
      <th>Meaning</th>
   </tr>
   <tr>
      <td>200 OK</th>
      <td>The stored document (object) with this objectId has been deleted.</th>
   </tr>
   <tr>
      <td>404 Not Found</th>
      <td>The document (object) with this objectId can not be found.</th>
   </tr>
   <tr>
      <td>409 Conflict</th>
      <td>The document (object) with this objectId could not be deleted due to retention.</th>
   </tr>
</table>
<h2 id="DeletingDocumentsviaCoreAPI-DeleteaVersionofaDocument">Deleting a Version of a Document <a href="#top">&uarr;</a></h2>
<p>To delete a version of a document from the system, you send a DELETE request to the URL <code>/dms-core/objects/{objectId}/versions/{versionNr}</code> using the corresponding <i>objectId</i> as well as the <i>versionNr</i>. <br/> The used version number must exist for the document (object). Note that if the version number indicates the current version of the document, the entire document - including all its versions - will be deleted.</p>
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
<h2 id="DeletingDocumentsviaCoreAPI-DeleteaReferencingDocument">Deleting a Link Document <a href="#top">&uarr;</a></h2>
<p>Stored documents (objects) usually consist of the content file and the metadata record. During the import you can also create so called link document: the <code>contentStreams</code> object refers to existing content in the system. Thus it just refers to an already stored content file but has its own metadata record.</p>
<p>Note that if you delete such a link document (object) the corresponding content file is deleted in the entire system and is also no longer available for the originally imported document.</p>
<h2 id="DeletingDocumentsviaCoreAPI-DeleteCompoundDocuments">Deleting Compound Documents <a href="#top">&uarr;</a></h2>
<p>For deleting compound documents please refer to <a href="./Compound-documents">"Compound Documents"</a>. It describes what compound documents are and what to consider when deleting compound documents.</p>