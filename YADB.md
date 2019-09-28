<h1 id="YADB">Yet Another Database endpoints</h1>
<p>&rarr; "<a href="https://yuuvis.io/Apis/Endpoints/dms-core-api">Try it out - API Component "YADB" ...</a>"
    <br/> &rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
<hr/>
<p>[<a href='#EndpointTag_Objects'>Objects</a>] | [<a href='#EndpointTag_Schema'>Schema</a>] | [<a href='#EndpointTag_Versioning'>Versioning</a>]
    <h2 id="EndpointTag_Objects">Objects <a href="#endpoint-overview">&uarr;</a></h2>
    <table>
        <tr>
            <td>DEL | Delete document by ID</td>
            <td>... deletes the document (object) that matches the given <i>objectId</i> parameter.
                <br/>&rarr; <a href="/Delete-documents">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>DEL | Delete document by ID (specified version)</td>
            <td>... deletes the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.
                <br/>&rarr; <a href="./Delete-documents">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>GET | Get a list of history entries by ID</td>
            <td>... retrieves information about the actions and modifications that have been carried out for the given document (object) - <i>objectId</i> parameter. Each action or modification is stored in a separate history entry.
                <br/>&rarr; <a href="./Retrieve-history-entries">Read about Retrieving the History Entries of a Document with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>GET | Get document content by ID</td>
            <td>... returns the original content file of the document (object) that matches the <i>objectId</i> parameter.
                <br/>&rarr; <a href="./Retrieve-documents">Read about Retrieving Documents with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>GET | Get document content by ID (specified version)</td>
            <td>... returns the content of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</td>
        </tr>
        <tr>
            <td>GET | Get document metadata by ID</td>
            <td>... returns the metadata related to the document (object) that matches the <i>objectId</i> parameter.</td>
        </tr>
        <tr>
            <td>GET | Get document metadata by ID (specified version)</td>
            <td>... returns the metadata of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</td>
        </tr>
        <tr>
            <td>POST | Search documents by search query</td>
            <td>... requires a JSON body containing your search query.
                <br/>The search parameters <i>skipCount</i> and <i>maxItems</i> allow paging for search queries, whereby <i>maxItems</i> defines the maximum number of entries in the hit list and <i>skipCount</i> the maximum number of entries to be skipped.
                <br/> &rarr; <a href="./Query-language">Learn about the yuuvis<sup>®</sup> CMIS-Based Query Language</a></td>
        </tr>
        <tr>
            <td>POST | Store one or more documents</td>
            <td>... requires a multipart body with a metadata parameter as well as a binary content parameter.
                <br/> Save your metadata as file (e.g. metadata.json) and use it for the <i>data</i> parameter. For the binary content, the <i>cid_63apple</i> parameter, you can use any file you'd like to store. If the request is successful, the metadata of the previously stored document will be returned in JSON format.
                <br/> &rarr; <a href="./Import-and-store">Read about Storing Documents with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>POST | Update document content by ID</td>
            <td>... updates the content file of the document (object) that matches the <i>objectId</i> parameter.
                <br/>You can name the content by passing the file name over to the <i>Content-Disposition</i> header.
                <br/> &rarr; <a href="./Update-documents">Read about Updating Documents with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>POST | Update document metadata by ID</td>
            <td>... updates the metadata of the document (object) that matches the <i>objectId</i> parameter.
                <br/>To update the metadata send the request with the new metadata as request body and the ID of the document (object) as <i>objectId</i>. If one of the properties is missing in the new metadata, it will be removed from the document (object).
                <br/> &rarr; <a href="./Update-documents">Read about Updating Documents with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>GET | Validate content digest by ID</td>
            <td>... validates the content digest for a stored document. Send a request with the <i>objectId</i> which generates a new content digest based on the currently stored document. This newly generated content digest is compared with the formerly generated and stored one.
                <br/> For already imported documents, using the "Store one or more documents" endpoint, a content digest is automatically generated and stored (<a href="https://tools.ietf.org/html/rfc6234" target="_blank">Secure Hash Algorythm, SHA256</a>)
                <br/>
            </td>
        </tr>
        <tr>
            <td>GET | Validate content digest of specified version by ID</td>
            <td>... validates the content digest of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</td>
        </tr>
    </table>
    <hr/>
    <h2 id="EndpointTag_Schema">Schema  <a href="#endpoint-overview">&uarr;</a></h2> &rarr; Read about "<a href="./Schema-definition">Schema Definition</a>"
    <br/> &rarr; Further related endpoints see <a href="./Admin">"Schema administration endpoints"</a>
    <br/>
    <table>
        <tr>
            <td>GET | Applied tenant schema</td>
            <td>... returns the applied schema of the tenant (JSON / XML) belonging to you as the logged on user. The applied schema is the tenant schema, enhanced by the global schema and the system properties.</td>
        </tr>
    </table>
    <h2 id="EndpointTag_Versioning">Versioning <a href="#endpoint-overview">&uarr;</a></h2>
    <table>
        <tr>
            <td>DEL | Delete document by ID (specified version)</td>
            <td>... deletes the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.
                <br/>&rarr; <a href="./Delete-documents">Read about Deleting Documents with the yuuvis<sup>®</sup> API</a></td>
        </tr>
        <tr>
            <td>GET | Get document content by ID (specified version)</td>
            <td>... returns the content of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</td>
        </tr>
        <tr>
            <td>GET | Get document metadata by ID (specified version)</td>
            <td>... returns the metadata of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</td>
        </tr>
        <tr>
            <td>GET | Get image rendition (specified version)</td>
            <td>... generates and returns a PNG file of the content's first page of version matching the versionNr of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</td>
        </tr>
        <tr>
            <td>GET | Get PDF rendition (specified version)</td>
            <td>... generates and returns a PDF rendition of the content version matching the versionNr of the document (object) that matches the objectId parameter.</td>
        </tr>
        <tr>
            <td>GET | Get text rendition (specified version)</td>
            <td>... generates and returns a text rendition of the content version matching the versionNr parameter of the document (object) that matches the objectId parameter.</td>
        </tr>
        <tr>
            <td>GET | Validate content digest of specified version by ID</td>
            <td>... validates the content digest of the version matching the <i>versionNr</i> parameter of the document (object) that matches the <i>objectId</i> parameter.</td>
        </tr>
    </table>
    <hr/>