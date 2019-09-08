<h1>Getting Started with the yuuvis<sup>®</sup> API</h1>
<!--<p>With yuuvis<sup>®</sup>, developers can realize customized content management solutions and services in a short time. Using yuuvis<sup>®</sup> API or yuuvis<sup>®</sup> RAD, the rapid application development platform,-->
<!--companies can modernize document management systems, build email archives, automate business processes or create completely custom solutions. Interoperability, scalability, flexibility at its finest.</p>-->
<p>Your blueprint to creating customized document management solutions quickly. </p>
<h2>First things first...</h2>
<ol>
	<li style="padding-bottom:1%;">Visit <a href="https://yuuvis.io/" target="_blank">https://yuuvis.io/</a> and click the <a href="https://yuuvis.io/signup/">Sign up</a> button, or visit the <a href="https://yuuvis.io/signup/" targe="_blank">Sign up</a> page to register for a yuuvis<sup>®</sup> Developer Portal account.</li>

	<li style="padding-bottom:1%;">You will receive an email verification, so be sure to check your email and click the link to activate your account.</li>
	<li>When you click the link, you will be directed to your profile inside the developer portal. Navigate to the Products page and select <strong>yuuvis<sup>®</sup> Ultimate</strong>.</br><image style="width:100vh; height:50vh; padding-top:1%; padding-bottom:2%;" src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/gettingStarted/products2_shade.png" alt="select tool type"/></li>
		<li>On the yuuvis<sup>®</sup> Ultimate product page, click the Subscribe button. </br><image style="width:100vh; height:50vh; padding-top:1%; padding-bottom:2%;" src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/gettingStarted/subscribe_shade.png" alt="subscribe button"/></li>
	<li>Name your instance whatever you like, then click Confirm. </br><image style="width:100vh; height:50vh; padding-top:1%; padding-bottom:2%;" src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/gettingStarted/confirmation_shade.png" alt="subscribe to button"/></li>
	<li style="padding-bottom:1%;">After subscribing, you will receive an email that informs you that your subscription has been approved within 24 hours.</li>
	<li>Once your account has been approved and access granted, navigate to your profile to access your API keys. There are two keys, Primary and Secondary (in case your Primary is compromised).</br><image style="width:100vh; height:60vh; padding-top:1%; padding-bottom:2%;" src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/gettingStarted/profile_shade.png" alt="subscription user portal"/></li>
	<li style="padding-bottom:1%;">Navigate to the Products page, select <strong>yuuvis<sup>®</sup> Ultimate</strong> again (don’t be fooled by the Subscribe button, which may still appear and when you land on the page). <br/>Select <strong><a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/ObjectsByObjectIdDelete" target="_blank">Core Capabilities (CRUD)</a></strong> to begin to work with your instance of yuuvis<sup>®</sup> API.</li>
</ol>
<h2>Getting started ....</h2>
<p>The following information provides the foundation for you to work with the yuuvis<sup>®</sup> API.</p>
<ol>
   <li><a href="https://yuuvis.io/Getting-Started" target="_blank">How to Sign Up for the Dev Platform ...</a></li>
   <li><a href="https://yuuvis.io/quick-start-api-intro-guide" target="_blank">Quick Start: API Intro Guide ...</a></li>
   <li><a href="https://yuuvis.io/docs/services/yuuvis-admin" target="_blank">Configuration and Settings</a> endpoints</li>
   <li><a href="https://yuuvis.io/docs/services/yuuvis-dms-core" target="_blank">Core Capabilities (CRUD)</a> endpoints</li>
</ol>
<h2>How to ...</h2>
<p>The following descriptions provide an introduction to the yuuvis<sup>®</sup> API. Learn how to upload documents (objects) into your centralized storage, retrieve and manage them. If you are new to content services and document management systems, please go through them in the order in which they are listed below. This order represents a logical progression in the knowledge of the product.</p>
<p>Please note that we use Java code samples for our "How to ..." descriptions.</p>
<ol>
   <!-- 
   <li><a href="https://yuuvis.io/how-to/login" target="_blank">Login to the yuuvis<sup>®</sup> API</a></li>-->
   <li><a href="https://yuuvis.io/how-to/import" target="_blank"><b>Import and Store Documents ...</b></a> 
      (<a href="https://yuuvis.io/how-to/import#ImportingDocumentsviaCoreAPI-ImportaSingleDocument" target="_blank">single</a> / <a href="https://yuuvis.io/how-to/import#ImportingDocumentsviaCoreAPI-ImportMultipleDocumentsinBatchMode" target="_blank">multiple</a>)
   </li>
    <!--
   <ul>
      <li><a href="https://yuuvis.io/how-to/import/compound" target="_blank">Compound Documents ...</a></li>
   </ul>
   -->
   <li><a href="https://yuuvis.io/how-to/retrieve" target="_blank"><b>Retrieve Documents ...</b></a> 
      (<a href="https://yuuvis.io/how-to/retrieve#RetrievingDocumentsviaCoreAPI-RetrievingDocumentsviaObjectID" target="_blank">via ObjectID</a> / <a href="https://yuuvis.io/how-to/retrieve#RetrievingDocumentsviaCoreAPI-RetrievingDocumentsviaSearchEndpoint" target="_blank">search endpoint</a> using <a href="https://yuuvis.io/how-to/CMIS" target="_blank">query language</a>)
   </li>
   <li><a href="https://yuuvis.io/how-to/retrieve_hist" target="_blank"><b>Retrieve the History Entries of a Document ...</b></a> 
      (<a href="https://yuuvis.io/how-to/retrieve_hist#RetrievingtheHistoryEntriesofaDocument-TheHistoryEntry" target="_blank">structure</a> / 
      <a href="https://yuuvis.io/how-to/retrieve_hist#RetrievingtheHistoryEntriesofaDocument-RetrieveHistoryEntriesofaDocument" target="_blank">retrieving entries</a> / 
      <a href="https://yuuvis.io/how-to/retrieve_hist#RetrievingtheHistoryEntriesofaDocument-WhichHistoryEntriesAreThere?" target="_blank">entry types</a>)
   </li>
   <li><a href="https://yuuvis.io/how-to/update" target="_blank"><b>Update Documents ...</b></a> 
      (<a href="https://yuuvis.io/how-to/update#UpdatingDocumentsviaCoreAPI-UpdateMetadata" target="_blank">index data</a> / 
      <a href="https://yuuvis.io/how-to/update#UpdatingDocumentsviaCoreAPI-UpdateContent" target="_blank">content</a> / 
      <a href="https://yuuvis.io/how-to/update#UpdatingDocumentsviaCoreAPI-Versioningversioning" target="_blank">versioning</a>)
   </li>
   <li><a href="https://yuuvis.io/how-to/delete" target="_blank"><b>Delete Documents ...</b></a> 
      (<a href="https://yuuvis.io/how-to/delete#DeletingDocumentsviaCoreAPI-DeleteaDocument" target="_blank">document</a> / 
      <a href="https://yuuvis.io/how-to/delete#DeletingDocumentsviaCoreAPI-DeleteaVersionofaDocument" target="_blank">version</a> / 
      <a href="https://yuuvis.io/how-to/delete#DeletingDocumentsviaCoreAPI-DeleteaReferencingDocument" target="_blank">link document</a> / 
      <a href="https://yuuvis.io/how-to/delete#DeletingDocumentsviaCoreAPI-DeleteCompoundDocuments" target="_blank">compound document</a>)
   </li>
   <li><a href="https://yuuvis.io/how-to/rendition" target="_blank"><b>Rendition Requests ...</b></a>
   (<a href="https://yuuvis.io/how-to/rendition" target="_blank">file types</a> / <a href="https://yuuvis.io/how-to/rendition#title-heading" target="_blank">extraction service</a>)</li>
   <li><a href="https://yuuvis.io/how-to/schema" target="_blank"><b>Schema Definition ...</b></a> 
   (<a href="https://yuuvis.io/how-to/schema#SchemaDefinition-Endpoints" target="_blank">retrieve, validate and update endpoints</a> /
         <a href="https://yuuvis.io/how-to/schema#SchemaDefinition-Structure" target="_blank">structure</a>)
   </li>
   <!-- <li><a href="https://yuuvis.io/how-to/rendition" target="_blank">What are Rendition Requests?</a></li> -->
   <!-- <li><a href="https://yuuvis.io/how-to/CMIS" target="_blank">CMIS-Based Query Language ...</a></li> -->
   <li><a href="https://yuuvis.io/glossary" target="_blank"><b>Glossary ...</b></a></li>
</ol>
<!-- <h2>Getting ready ....</h2> -->
<!-- <p>Just getting started with our yuuvis<sup>®</sup> API, or considering trying it for the first time? We've put together a list of requirements to help you get ready. </br>Dive right in and get started on your own.</p> -->
<!-- <ol>
   <li><a href="https://yuuvis.io/how-to/buildtool" target="_blank">Let a Build Tool Support you ...</a></li>
   <li><a href="https://yuuvis.io/how-to/requests" target="_blank">Configure your Client for HTTP Requests ...</a></li>
   <li><a href="https://yuuvis.io/how-to/permissions" target="_blank">Check out your Permissions ...</a></li>
</ol> -->