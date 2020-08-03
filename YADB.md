<h1 id="YADB">Yet Another Database endpoints</h1>
<p id="top">&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">Try it out - API Component "YADB"</a>
    <br/> &rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
<hr/>
<p>[<a href='#EndpointTag_Objects'>Objects</a>] | [<a href='#EndpointTag_Schema'>Schema</a>] | [<a href='#EndpointTag_Versioning'>Versioning</a>]
<hr/>
<h2 id="EndpointTag_Objects">Objects <a href="#top">&uarr;</a></h2>
&rarr; Read about "<a href="./Import-and-store">Import/Store</a>" | "<a href="./Retrieve-documents">Retrieve</a>" | "<a href="./Update-documents">Update</a>" | "<a href="./Delete-documents">Delete</a>"
    <table>
	        <tr>
            <td width=5%>GET</td>
			<td width=25%>Get document metadata <br/>by ID</td>
            <td width=70%>... returns the metadata related to the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Metadata">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Metadata">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Metadata">Java call</a></td>
        </tr>
        <tr>
            <td>POST</td>
			<td>Update document metadata <br/>by ID</td>
            <td>... updates the metadata of the document (object) that matches the <i>objectId</i> path parameter.
                <br/>To update the metadata send the request with the new metadata as request body and the ID of the document (object) as <i>objectId</i>. If one of the properties is missing in the new metadata, it will be removed from the document (object).<br/><code>.../dms-core/objects/{objectId}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object-Update-Metadata">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/post-to-yuuvis%C2%AE/Post-Object-Update-Metadata">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object-Update-Metadata">Java call</a></td>
        </tr>
        <tr>
            <td>PATCH</td>
			<td>Patch Update document metadata <br/>by ID</td>
            <td>... updates only the values of the metadata properties included in the request body of the document (object) that matches the <i>objectId</i> path parameter.
                <br/>To update the metadata send the request with the new metadata as request body and the ID of the document (object) as <i>objectId</i>. A property value can be removed by sending null as the new value. 
                <br/><code>.../dms-core/objects/{objectId}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object-Update-Metadata">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/post-to-yuuvis%C2%AE/Post-Object-Update-Metadata">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object-Update-Metadata">Java call</a></td>
        </tr>	
        <tr>
            <td>DEL</td>
			<td>Delete document <br/>by ID</td>
            <td>... deletes the document (object) that matches the given <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/delete-from-yuuvis%C2%AE/Delete-Object">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/delete-from-yuuvis%C2%AE/Delete-Object">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/delete-from-yuuvis%C2%AE/Delete-Object">Java call</a></td>
        </tr>        
        <tr>
            <td>GET</td>
			<td>Validate content digest <br/>by ID</td>
            <td>... validates the content digest for a stored document. Send a request with the <i>objectId</i> which generates a new content digest based on the currently stored document. This newly generated content digest is compared with the formerly generated and stored one.
                <br/> For already imported documents, using the "Store one or more documents" endpoint, a content digest is automatically generated and stored (<a href="https://tools.ietf.org/html/rfc6234" target="_blank">Secure Hash Algorythm, SHA256</a>)
            <br/><code>.../dms-core/objects/{objectId}/actions/validate/digest</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Digest">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Content-Digest">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Digest">Java call</a></td>
        </tr>
        <tr>
            <td>GET</td>
			<td>Get document content <br/>by ID</td>
            <td>... returns the original content file of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/contents/file</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Content">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content">Java call</a></td>
        </tr>
        <tr>
            <td>POST</td>
			<td>Update document content <br/>by ID</td>
            <td>... updates the content file of the document (object) that matches the <i>objectId</i> parameter.
                <br/>You can name the content by passing the file name over to the <i>Content-Disposition</i> header.<br/><code>...​/dms-core/objects​/{objectId}​/contents​/file</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object-Update-Content">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/post-to-yuuvis%C2%AE/Post-Object-Update-Content">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object-Update-Content">Java call</a></td>
        </tr>
       <tr>
            <td>GET</td>
			<td>Get a list of history entries <br/>by ID</td>
            <td>... retrieves information about the actions and modifications that have been carried out for the given document (object) - <i>objectId</i> parameter. Each action or modification is stored in a separate history entry.<br/><code>.../dms-core/objects/{objectId}/history</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-History">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-History">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-History">Java call</a></td>
        </tr>
		<tr>
            <td>GET</td>
			<td>Get document metadata <br/>by ID (specified version)</td>
            <td>... returns the metadata of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Metadata-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Metadata-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Metadata-Version">Java call</a></td>
        </tr>
        <tr>
            <td>DEL</td>
			<td>Delete document <br/>by ID (specified version)</td>
            <td>... deletes the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/delete-from-yuuvis%C2%AE/Delete-Object-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/delete-from-yuuvis%C2%AE/Delete-Object-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/delete-from-yuuvis%C2%AE/Delete-Object-Version">Java call</a></td>
        </tr>
        <tr>
            <td>GET</td>
            <td>Get document content <br/>by ID (specified version)</td>
            <td>... returns the content of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}/contents/file</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Content-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Version">Java call</a></td>
        </tr>	
        <tr>
            <td>GET</td>
			<td>Validate content digest<br/>by ID (specified version)</td>
            <td>... validates the content digest of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}/actions/validate/digest</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Digest-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Content-Digest-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Digest-Version">Java call</a></td>
         </tr>
        <tr>
            <td>POST</td>
            <td>Store one or more documents</td>
            <td>... requires a multipart body with a metadata parameter as well as a binary content parameter.
                <br/> Save your metadata as file (e.g. metadata.json) and use it for the <i>data</i> parameter. For the binary content, the <i>cid_63apple</i> parameter, you can use any file you'd like to store. If the request is successful, the metadata of the previously stored document will be returned in JSON format.<br/><code>...
​/dms-core/objects</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/post-to-yuuvis%C2%AE/Post-Object">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/post-to-yuuvis%C2%AE/Post-Object">Java call</a></td>
        </tr>
        <tr>
            <td>POST</td>
			<td>Search documents <br/>by search query</td>
            <td>... requires a JSON body containing your search query.
                <br/>The search parameters <i>skipCount</i> and <i>maxItems</i> allow paging for search queries, whereby <i>maxItems</i> defines the maximum number of entries in the hit list and <i>skipCount</i> the maximum number of entries to be skipped.<br/><code>.../dms-core/objects/search</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/post-to-yuuvis%C2%AE/Post-Search-Query">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/post-to-yuuvis%C2%AE/Post-Search-Query">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/post-to-yuuvis%C2%AE/Post-Search-Query">Java call</a></td>
        </tr>
    </table>
    <hr/>
    <h2 id="EndpointTag_Schema">Schema  <a href="#top">&uarr;</a></h2> &rarr; Read about "<a href="./Schema-definition">Schema Definition</a>"
    <br/> &rarr; Further related endpoints see <a href="./Admin">"Schema administration endpoints"</a>
    <br/>
    <table>
        <tr>
            <td width=5%>GET</td>
			<td width=25%>Applied tenant schema</td>
            <td width=70%>... returns the applied schema of the tenant (JSON / XML) belonging to you as the logged on user. The applied schema is the tenant schema, enhanced by the global schema and the system properties.<br/><code>.../dms-core/schema/native</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Tenant-Schema-Applied">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Tenant-Schema-Applied">Java Script call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Tenant-Schema-Applied">Java call</a></td>
        </tr>
    </table>
    <h2 id="EndpointTag_Versioning">Versioning <a href="#top">&uarr;</a></h2>
&rarr; Read about "<a href="./Update-documents#UpdatingDocumentsviaCoreAPI-Versioningversioning">Versioning</a>"<br/>
   <table>
         <tr>
            <td width=5%>GET</td>
			<td width=25%>Get document metadata <br/>by ID (specified version)</td>
            <td width=70%>... returns the metadata of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Metadata-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Metadata-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Metadata-Version">Java call</a></td>
        </tr>
		<tr>
            <td>DEL</td>
			<td>Delete document <br/>by ID (specified version)</td>
            <td>... deletes the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/delete-from-yuuvis%C2%AE/Delete-Object-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/delete-from-yuuvis%C2%AE/Delete-Object-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/delete-from-yuuvis%C2%AE/Delete-Object-Version">Java call</a></td>
        </tr>
        <tr>
            <td>GET</td>
			<td>Get document content <br/>by ID (specified version)</td>
            <td>... returns the content of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}/contents/file</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Content-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Version">Java call</a></td>
        </tr>
        <tr>
            <td>GET</td>
			<td>Validate content digest <br/>by ID (specified version)</td>
            <td>... validates the content digest of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.<br/><code>.../dms-core/objects/{objectId}/versions/{versionNr}/actions/validate/digest</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Digest-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Object-Content-Digest-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Object-Content-Digest-Version">Java call</a></td>
        </tr>
    </table>