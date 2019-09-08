<h1>Glossary ...</h1>
<p><font size="6">[<a href='#C'>C</a>]  [<a href='#D'>D</a>]  [<a href='#E'>E</a>]  [<a href='#H'>H</a>]  [<a href='#I'>I</a>]  [<a href='#M'>M</a>]  [<a href='#R'>R</a>]  [<a href='#S'>S</a>]  [<a href='#T'>T</a>]</font></p>
<hr>
<h2 id="C">C</h2>
<ul>
    <li>
        <div><b>CMIS</b></div>
        <div>The CMIS-Based Query Language serves to standardize DMS requests with the yuuvis<sup>®</sup> API. It consists of a subset of the SQL-92 grammar, augmented by a syntax for requesting full text. Thus, the CMIS query language provides a relational view of the data. The virtual tables requested in the FROM clause correspond to DMS object types and the virtual columns requested in SELECT correspond to the CMIS properties (metadata).
        </br>>> <a href="https://yuuvis.io/how-to/CMIS" target="_blank">"How to ... | CMIS-Based Query Language"</a></div>
    </li>
	</br>
	<li>
        <div><b>Compound document</b></div>
        <div>Compound documents are combinations of the binary coding of several individual documents, which can be translated back into the individual documents by means of the intervals (ranges) in which the binary content of individual documents can be found. Compound documents consist of content and index data, just like any other document (object) in the system.</br>
		<!-- >> <a href="https://yuuvis.io/how-to/import/compound" target="_blank">"How to ... | Compound Documents ..."</a> -->
		</div>
    </li>
    </br>
	<li>
        <div><b>Content digest</b></div>
        <div>When a document is stored a content digest is generated automatically (<a href="https://tools.ietf.org/html/rfc6234" target="_blank">Secure Hash Algorithm, SHA256</a>).
        This digest is returned as a hex-encoded value and is stored together with the index data of the document. The digest is the only sure way of identifying that object.
        The hex-encoded value allows you to verify that e.g. the document remained unchanged.
		</br>>> <a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsActionsValidateDigestByObjectIdGet?" target="_blank">"Endpoint | Validate content digest by ID ..."</a></div>
    </li>
</ul>

<hr>
<h2 id="D">D</h2>
<ul>
    <li>
        <div id="Document"><b>Document (object)</b></div>
        <div>Business objects of a type that generally contain a document file in addition to its index data (metadata).
            <br>Document files can be text documents, e-mails, image files, video, etc.
			</br>>> <a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsPost?" target="_blank">"Endpoint | Store one or more documents ..."</a></div>
    </li>
</ul>

<hr>
<h2 id="E">E</h2>
<ul>
    <li>
        <div><b>Endpoint (operation)</b></div>
        <div>The various yuuvis<sup>®</sup> API products provide a set of endpoints (functions) related to the context of the product. E.g., the yuuvis<sup>®</sup> API Convert offers endpoints to deal with renditions.
		</br>An endpoint is one end of a communication channel you use as touchpoint for interacting with the yuuvis<sup>®</sup> API from your web application, for example. It can include a URL of a server or service and is the location from which the resources can be accessed to carry out their function.</div>
    </li>
    </br>
</ul>

<hr>
<h2 id="H">H</h2>
<ul>
    <li>
        <div><b>History</b></div>
        <div>The history of a business object gives detailed information about the actions and modifications that have been carried out for a given object, e. g., the creation of a document or download of the document file as PDF. Each action or modification is stored in a separate history entry.
		</br>>> <a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsHistoryByObjectIdGet?" target="_blank">"Endpoint | Get a list of history entries by ID"</a></div>
    </li>
</ul>

<hr>
<h2 id="I">I</h2>
<ul>
    <li>
        <div id="IndexData"><b>Index data</b></div>
        <div>Index data describes the specific properties of a <a href='#Document'>business object</a>. These properties can be used as search parameters to find business objects in the system. 
		</br>>> <a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsByObjectIdGet?" target="_blank">"Endpoint | Get document index data by ID"</a></div>		
    </li>
</ul>

<hr>
<h2 id="M">M</h2>
<ul>
    <li>
        <div><b>Metadata</b></div>
        <div>In yuuvis<sup>®</sup>, metadata are object properties that are determined by the system, e. g., the creator or creation time of an object. 
		</br>In a more general meaning, metadata are properties of document files, e. g., the sender and recipient of an email, and can be used as <a href='#IndexData'>index data</a> for <a href='#Document'>business object</a> via extraction.
        </div>
    </li>
    </br>
    <li>
        <div><b>Multipart body</b></div>
        <div>For transferring data of several types (e.g. a binary file along with a JSON object) in a single request you typically use multipart body. This type of request combines one or more sets of data, separated by boundaries, into a single body.</div>
    </li>
</ul>

<hr>
<h2 id="R">R</h2>
<ul>
    <li>
        <div><b>Rendition</b></div>
        <div>Document conversion that allows you to carry out transformation processes of various document files into text, pdf, image and more. The PDF can be used, for example, for document previews or dispatching options.
		</br>>> <a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/get-dms-objects-objectid-contents-renditions-pdf?" target="_blank">"Endpoint | Get a PDF rendition"</a></div>
    </li>
</ul>

<hr>
<h2 id="S">S</h2>
<ul>
    <li>
        <div><b>Subscription</b></div>
        <div>A subscription is an agreement to use one or more yuuvis<sup>®</sup> products.</div>
    </li>
</ul>

<hr>
<h2 id="T">T</h2>
<ul>
    <li>
        <div><b>Tenant</b></div>
        <div>A client organization that is served by yuuvis<sup>®</sup>. This organization’s data is stored in a separate database.
		</br>A specific instance of yuuvis<sup>®</sup> with accounts and groups.
		</br>>> <a href="https://yuuvis.io/docs/services/yuuvis-admin/operations/get-admin-schema?" target="_blank">"Endpoint | Get the raw tenant schema"</a></div>
    </li>
</ul