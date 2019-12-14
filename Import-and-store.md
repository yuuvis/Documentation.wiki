<h1>How to Import and Store Documents</h1>
<p id="top">&rarr; "<a href="https://yuuvis.io/Apis/Endpoints/dms-core-api">Try it out - API Component "YADB"</a>"<br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
<hr/>
<p>This "How to" describes how to import and store documents (objects) using the yuuvis<sup>®</sup> API.</p>
<div>
   <ul>
      <li>
         <a href='#ImportingDocumentsviaCoreAPI-ImportaSingleDocument'>Importing and Storing a Single Document</a>
        <ul>
        <li><a href='#ImportingDocumentsviaCoreAPI-ImportaSingleDocument'>Import using multipart requests</a>
          <ul>
            <li><a href='#ImportingDocumentsviaCoreAPI-Request'>Request</a></li>
            <li><a href='#ImportingDocumentsviaCoreAPI-Response'>Response</a></li>
          </ul>
        </li>
        <li><a href='#TwoPartPartImport'>Import using two POST requests</a></li>
      </li>
      <li>
         <a href='#ImportingDocumentsviaCoreAPI-ImportMultipleDocumentsinBatchMode'>Importing and Storing Multiple Documents in Batch Mode</a>
         <ul>
            <li><a href='#ImportingDocumentsviaCoreAPI-Request.1'>Request</a></li>
            <li><a href='#ImportingDocumentsviaCoreAPI-Response.1'>Response</a></li>
         </ul>
      </li>
    <li><a href="#ImportingDocumentsviaCoreAPI-ImportCompoundDocuments">Importing Compound Documents</a></li>
    <li><a href="#ImportingDocumentsviaCoreAPI-ContentDigestGeneration">Content Digest - Generation and Validation</a></li>
   </ul>
</div>
<h2 id="ImportingDocumentsviaCoreAPI-ImportaSingleDocument">Importing and Storing a Single Document <a href="#top">&uarr;</a></h2>
<h3 id="MultiPartImport">Import using multipart requests <a href="#top">&uarr;</a></h3>
<p>To import and store a document (object), you must have at least the metadata ready - the content file itself is optional unless you have modified the schema (per document type you define whether a content file is required, optional or not allowed - <a href='./Schema-definition#SchemaDefinition-DocumentObjectTypeDefinitions'>"Document Object Type Definitions"</a>, contentStreamAllowed).</p>
<p>Format for the metadata file:</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>metaData.json</b></div>
   <div>
      <pre>{
    &quot;objects&quot;: [{
        &quot;properties&quot;: {
            &quot;system:objectTypeId&quot;: {
                &quot;value&quot;: &quot;document&quot;
            },
            &quot;Name&quot;: {
                &quot;value&quot;: &quot;test import&quot;
            }
        },
        &quot;contentStreams&quot;: [{
            &quot;cid&quot;: &quot;cid_63apple&quot;
        }]
    }]
}</pre>
   </div>
</div>
<p>In this example, the schema contains an object type <code>document</code> with the <code>Name</code> property, which may or must have content. <br/>The content is referenced in the <code>contentStreams</code> object by specifying a <code>cid</code> (multipart content ID). In the example, the <code>cid</code> references a multipart content with content ID <code>cid_63apple</code>.</p>
<p>A content file can be in different file formats. We recommend to specify the format correctly in the metadata and in the multipart request. If the content type is not specified, it is automatically determined during the content analysis. If the content type determination is not clear or the content analysis is switched off, the content type <code>application/octet-stream</code> is used.</p>
<p>In the example we have chosen a text file (content-Type: <code>text/plain</code>).</p>
<h4 id="ImportingDocumentsviaCoreAPI-Request">Request</h4>
<p>To import and store a document (object) in the system, you send a POST request to the URL <code>/dms-core/objects</code> with a multipart body consisting of metadata and, if applicable, a content file to be stored (<a href="https://yuuvis.io/Apis/Endpoints/dms-core-api">"POST store one or more documents"</a> endpoint). To construct such a request, use a <code>MultipartBody.Builder()</code>, which allows you to build the request body from several FORM parts as follows.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Building the Multipart Body with OkHttp3</b></div>
   <div>
      <pre>RequestBody requestBody = new MultipartBody.Builder()
        .setType(MultipartBody.FORM)
        .addFormDataPart(&quot;data&quot;, &quot;metaData.json&quot;,
			RequestBody.create(MediaType.parse(&quot;application/json; charset=utf-8&quot;), 
				new File(&quot;./src/main/resources/metaData.json&quot;)))
        .addFormDataPart(&quot;cid_63apple&quot;, &quot;test.txt&quot;,
        	RequestBody.create(MediaType.parse(&quot;text/plain; charset=utf-8&quot;),
               	new File(&quot;./src/main/resources/test.txt&quot;)))
        .build();</pre>
   </div>
</div>
<p>Use a <code>Request.Builder()</code> to create a request object with the multipart body, headers, and the URL. <br/> The header <em>Ocp-Apim-Subscription-Key</em> is necessary because it contains the user information to access the endpoint.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Building a POST Request for an Import</b></div>
   <div>
      <pre>Request request = new Request.Builder()
        .header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;/dms-core/objects&quot;)
        .post(requestBody)
        .build();</pre>
   </div>
</div>
<h4 id="ImportingDocumentsviaCoreAPI-Response">Response</h4>
<p>To display the response of the yuuvis<sup>®</sup> API to the console, create an associated response object when the request is executed. Please note that an IOException can be thrown by the OkHttpClient when creating the response object.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Handling any IOException</b></div>
   <div>
      <pre>try{	
	Response response = client.newCall(request).execute();
	System.out.println(response.body().string());	//print to console
} catch (IOException e) {
	e.printStackTrace();
}</pre>
   </div>
</div>
<table>
	<tr>
	<th>Status Code</th>
	<th>Meaning</th>
	</tr>
	<tr>
      <td>200</td>
      <td>OK</td>
   </tr>
   <tr>
      <td>401</td>
      <td>Unauthorized</td>
   </tr>
   <tr>
      <td>404</td>
      <td>Not Found</td>
   </tr>
   <tr>
      <td>422</td>
      <td>Invalid Metadata</td>
   </tr>
</table>
<h3 id="TwoPartPartImport">Import using two POST requests <a href="#top">&uarr;</a></h3>
<p>Using the content type <code>'multipart/form-data'</code> with purely binary body parts can be tricky to implement with certain languages or libraries (i.e. C++; JavaScript Axios…). If you are struggling with the multipart requests, you should consider using the alternative import method consisting of two HTTP POST requests, in which metadata is imported first and content is updated to the created object second.</p>
<p><b>Note</b> that this option is only available if the object you are trying to create is of a type that allows for missing content (<a href="./Schema-definition#SchemaDefinition-DocumentObjectTypeDefinitions">"Document Object Type Definitions, contentStreamAllowed"</a>).</p>
<p>To import metadata without content, you simply post the metadata.json file to the <a href="https://yuuvis.io/Apis/Endpoints/dms-core-api">"POST Update document index data by ID" endpoint</a>, (<code>/dms-core/objects</code>) of the yuuvis<sup>®</sup> API. From the response of your HTTP POST request, you retrieve the <code>objectId</code> of your new metadata object.</p>
<p>Using this <code>objectId</code>, you can construct the URL for updating you content, to which you post your content file with an appropriate content type. This update is similar to the content update described in the <a href="./Update-documents">"Update Documents"</a>. Once your update is completed, you will end up with a complete (metadata + content) document.
<p><b>Important:</b> if you use the two HTTP POST requests the version number will have incremented during the update, so the initial version of our complete document would be '2' instead of '1' for documents imported using a multipart request.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Two POST requests with OkHttp3</b></div>
   <div>
      <pre>
import okhttp3.*;
import okhttp3.MediaType;
import org.json.JSONObject;

import java.io.File;
import java.net.CookieManager;
import java.net.CookiePolicy;
import java.util.concurrent.TimeUnit;

public class SimpleTwoPartImport {
    public static final MediaType JSON = MediaType.parse("application/json; charset=utf-8");
    public static final MediaType PLAINTEXT = MediaType.parse("text/plain; charset=utf-8");
    public static final String key = "";
    public static final String baseUrl = "https://api.yuuvis.io";

    public static String metadataFilePath = "D:\\Projects\\metaData.json";
    public static String contentFilePath = "D:\\Projects\\test.txt";

    public static void main(String[] args) {
        try{
            OkHttpClient.Builder builder = new OkHttpClient.Builder();
            builder.cookieJar(new JavaNetCookieJar(new CookieManager(null, CookiePolicy.ACCEPT_ALL)));
            OkHttpClient client = builder.build();

            //first, only import Metadata
            Request importMetadataRequest = new Request.Builder()
                    .header("Ocp-Apim-Subscription-Key", key)
                    .url(baseUrl+"/dms-core/objects")
                    .post(RequestBody.create(JSON, new File(metadataFilePath)))
                    .build();

            Response importMetadataResponse = client.newCall(importMetadataRequest).execute();
            String importMetadataResponseBodyString = importMetadataResponse.body().string();
            System.out.println(importMetadataResponseBodyString);

            //then extract the objectID from the response
            JSONObject importResponseJsonObject = new JSONObject(importMetadataResponseBodyString);
            String objectId = importResponseJsonObject
                    .getJSONArray("objects")
                    .getJSONObject(0)
                    .getJSONObject("properties")
                    .getJSONObject("system:objectId")
                    .getString("value");

            //our backend is eventually consistent, so a timer ensures that the system ...
            // ... has converged to the latest current state
            TimeUnit.SECONDS.sleep(1);
            //finally update the content to the /contents/file endpoint of our object
            Request updateContentRequest = new Request.Builder()
                    .header("Ocp-Apim-Subscription-Key", key)
                    .header("Content-Disposition", "attachment; filename=\"test.txt\"")
                    .url(baseUrl+"/dms-core/objects/"+objectId+"/contents/file")
                    .post(RequestBody.create(PLAINTEXT, new File(contentFilePath)))
                    .build();
            Response updateContentResponse = client.newCall(updateContentRequest).execute();
            System.out.println(updateContentResponse.code());
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}</pre>
</div>
</div>
<h2 id="ImportingDocumentsviaCoreAPI-ImportMultipleDocumentsinBatchMode">Importing and Storing Multiple Documents in Batch Mode <a href="#top">&uarr;</a></h2>
<p>If you would like to import and store multiple documents (objects) at the same time, you can use the same endpoint: <a href="https://yuuvis.io/Apis/Endpoints/dms-core-api">"POST store one or more documents"</a>. <br/>Instead of a single object, the <code>objects</code> list consists of several metadata records. The individual content files of the objects then each require a unique <code>cid</code> as the name of the FormDataParts in the multipart request. This <code>cid</code> is referenced in the associated metadata record in the <code>contentStreams</code> list, which allows metadata to be uniquely assigned to content.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>metaDataBatch.json</b></div>
   <div>
      <pre>{
    &quot;objects&quot;: [{
        &quot;properties&quot;: {
            &quot;system:objectTypeId&quot;: {
                &quot;value&quot;: &quot;document&quot;
            },
            &quot;Name&quot;: {
                &quot;value&quot;: &quot;test import object 1&quot;
            }
        },
        &quot;contentStreams&quot;: [{
            &quot;cid&quot;: &quot;cid_63apple&quot;
        }]
    },
    {
      &quot;properties&quot;: {
            &quot;system:objectTypeId&quot;: {
                &quot;value&quot;: &quot;document&quot;
            },
            &quot;Name&quot;: {
                &quot;value&quot;: &quot;test import object 2&quot;
            }
        },
        &quot;contentStreams&quot;: [{
            &quot;cid&quot;: &quot;cid_64apple&quot;
        }]
    }]
}</pre>
   </div>
</div>
<h3 id="ImportingDocumentsviaCoreAPI-Request.1">Request <a href="#top">&uarr;</a></h3>
<p>In the multipart body, you create a separate FormDataPart for the content of each object, whose first parameter is the content ID (<code>cid</code>).</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Building a POST Request for a Batch Import</b></div>
   <div>
      <pre>RequestBody batchImportRequestBody = new MultipartBody
        .Builder()
        .setType(MultipartBody.FORM)
        .addFormDataPart(&quot;data&quot;,
        	&quot;metaDataBatch.json&quot;,
           	RequestBody.create(MediaType.parse(&quot;application/json; charset=utf-8&quot;),
				new File(&quot;./src/main/resources/metaDataBatch.json&quot;)))
        .addFormDataPart(&quot;cid_63apple&quot;,
        	&quot;test1.txt&quot;,
           	RequestBody.create(MediaType.parse(&quot;text/plain; charset=utf-8&quot;),
				new File(&quot;./src/main/resources/test1.txt&quot;)))
        .addFormDataPart(&quot;cid_64apple&quot;,
			&quot;test2.txt&quot;,
			RequestBody.create(MediaType.parse(&quot;text/plain; charset=utf-8&quot;),
				new File(&quot;./src/main/resources/test2.txt&quot;)))
  		.build();</pre>
   </div>
</div>
<p>The assembly of the request object is identical to the normal import.</p>
<h3 id="ImportingDocumentsviaCoreAPI-Response.1">Response <a href="#top">&uarr;</a></h3>
<p>If successful, the response object contains a multi-element <code>objects</code> list that contains the metadata records of all documents (objects) imported in this batch import.</p>
<h2 id="ImportingDocumentsviaCoreAPI-ImportCompoundDocuments">Importing Compound Documents <a href="#top">&uarr;</a></h2>
<p>For importing compound documents please refer to <a href="./Compound-documents">"Compound Documents"</a>. It describes what compound documents are and what to consider when importing compound documents.</p>

<h2 id="ImportingDocumentsviaCoreAPI-ContentDigestGeneration">Content Digest - Generation and Validation <a href="#top">&uarr;</a></h2>
<p>For already imported documents, using the <a href="https://yuuvis.io/Apis/Endpoints/dms-core-api">"Store one or more documents (POST)"</a> endpoint, a content digest is automatically generated and stored (<a href="https://tools.ietf.org/html/rfc6234" target="_blank">"Secure Hash Algorythm, SHA256"</a>)</p>
<p>To validate the content digest for a stored document, you use the "Validate content digest by ID" endpoint. Send a request with the <i>objectId</i> which generates a new content digest based on the currently stored document. This newly generated content digest is compared with the formerly generated and stored one.</p>
<p>To validate the content digest of a specific document (object) version, simply add a <code>/versions/{versionNr}</code> between the <i>objectId</i> and the suffix beginning with <code>/actions</code>.
<h3>Responses <a href="#top">&uarr;</a></h3>
<table>
    <tr>
      <th>Status Code</th>
      <th>Meaning</th>
    </tr>
    <tr>
     <td>200</td>
     <td>OK - The value of the content digest of the specified version stored in the index data is still correct.</td>
   </tr>
    <tr>
     <td>404</td>
     <td>Not Found - The document (object) with this objectId and this version number can not be found.</td>
   </tr>
    <tr>
     <td>409</td>
     <td>Conflict - The generated content digest of the specified version does not match the value stored in the index data.</td>
   </tr>
</table>