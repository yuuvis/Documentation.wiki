<h1>yuuvis<sup>®</sup> API Intro Guide</h1>
<p>Your blueprint to creating customized document management solutions quickly.</p>
<h2>First things first...</h2>
<ol>
	<li style="padding-bottom:1%;">To get started with using the yuuvis API® you will need to add something to your instance, for this we will use the Postman App. If you don't have Postman already, you can download it here <a href="https://www.getpostman.com/downloads/" target="_blank">https://www.getpostman.com/downloads/</a></li><br>
	<li>Next head over to our GitHub page <a href="https://github.com/yuuvis/Postman">https://github.com/yuuvis/Postman</a>; Fork it and Clone it. Or you can simply download the Zip file.</li><br>
<li>Next open Postman and select <i>File | Import</i> to import the repository into your Postman Collection <b>(1)</b>.<br>XXXXX figure 1 XXXXX</li><br>
<li>To make things easier for yourself you should set-up some an Environment Variable for yourself. Select the Manage Environment <b>(2)</b> button on the top right and select Add on the bottom right; from there you can name your Managed Environment and add your variables and the values for each <b>(3)</b>.<br>XXXXX figure 2 XXXXX<br>XXXXX figure 3 XXXXX</li><br>
<li>Now we will be setting up a multipart POST request, used for transferring data of several types; this will send over your content body and your metaData body in a single request. Select the Insert Object POST request. To upload a document, first create two files: metadata.json and content file on your local machine.<br>The JSON file MUST be named metadata.json, but the other file can be ANY type of file. In the JSON file, enter the following JSON  <b>(4)</b><br><br>
<b>Figure 4</b>
<div style="width:100vh; border-bottom-width: 1px;">
<pre>
        {
            "objects": [
              {
                "properties": {
                  "enaio:objectTypeId": {
                    "value": "document"
                  },
                  "Name": {
                    "value": "my document"
                  }
                },
                "contentStreams": [
                  {
                    "cid": "cid_63apple"
                  }
                ]
              }
            ]
        }        
</pre></div></li><br>
<li>Setup your request body with your metadata.json file and your content file <b>(5)</b>.<br><br>
<b>Figure 5</b>
    <ul>
        </br>
        <li>"data" : "select your metadata.json file"</li>
        <li>"cid_63apple" : "select your content file"</li>
    </ul><br>
cid_63apple - is the Content-ID ("cid": "cid_63apple") in the contentStreams part of the metadata. This Content-ID appears again below in the multipart request body and represents the email content.<br><br>XXXXX figure 5 XXXXX
<li>


    <li>We need to make a folder to hold your call inside of so feel free to fill in the request name, request description, and collection name; name it whatever you would like and save the collection. <strong>(see figure II)</strong><br/>
       <image style="width:130vh; height:70vh; margin-top:1%; margin-bottom:2%;"src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/New%20Get%20Start%20folder/fillINYourInfoPostman-1.png"/></li>
	<li style="padding-bottom:1%;">Now we will be setting up a multipart POST request, used for transferring data of several types; this will send over your content body in a single request. To get started setting up your POST request, use the POST URL inside the input bar <strong>"https://api.yuuvis.io/dms/objects"</strong> and Setup your API key info under the <strong>authorization</strong> tab. <strong>(see figure III)</strong>
    <ul>
        </br>
        <li>“Key” : “Ocp-Apim-Subscription-Key”</li>
        <li>“Value” : “Your Personal API Key”</li>
    </ul>
	<image style="width:130vh; height:70vh; margin-top:1%; margin-bottom:2%;"src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/New%20Get%20Start%20folder/page%20number%203%20for%20quick%20start%20guide-1.png"/></li>
	<li>Next, we set up the <strong>headers</strong> interface of the yuuvis® API, which allows you to perform various actions on HTTP request and response headers. These actions include retrieving, setting, adding to, and removing. <strong>(see figure IV)</strong>
    <ul>
        </br>
        <li>“Content-Type” : “type”</li>
        <li>“Ocp-Apim-Subscription-Key” : “Your Personal API Key”</li>
    </ul>
	<image style="width:130vh; height:70vh; margin-top:1%; margin-bottom:2%;"src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/New%20Get%20Start%20folder/AddingTheHeaders.png"/></li>
	<li>Uploading a Document<br/>
        To upload a document, first create two files: Xxx.json (e.g. metadata.json) and content file on you local machine. <br/>The file for the metadata MUST be a JSON file with the suffix ".json", but the other file can be ANY type of file. In the JSON file, enter the following JSON<br/><br/>
		
<li style="padding-bottom:1%;">Setup your request <strong>body</strong> with your metadata.json file and your content file. <strong>(see figure V)</strong>
    <ul>
        </br>
        <li>"data" : "select your metadata.json file"</li>
        <li>"cid_63apple" : "select your content file"</li>
    </ul>
<image style="width:130vh; height:70vh; margin-top:1%; margin-bottom:2%;"src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/New%20Get%20Start%20folder/AddingTheBody.png"/></li>
<li style="padding-bottom:1%;">Finally, click <strong>SEND</strong>. You should receive a 200 response and see a response JSON payload similar to the following:<br/>
<strong>Response data</strong>
<div style="width:100vh; border-bottom-width: 1px;">
<pre>
        {
            "objects": [
              {
                "properties": {
                  "enaio:objectId": {
                    "value": "8ea46fdd-9aeb-40ff-b6af-6611647db38c"
                  },
                  "enaio:baseTypeId": {
                    "value": "enaio:document"
                  },
                  "enaio:objectTypeId": {
                    "value": "document"
                  },
                  "enaio:secondaryObjectTypeIds": {
                    "value": [
                      "enaio:rmDestructionRetention"
                    ]
                  },
                  "enaio:createdBy": {
                    "value": "5d13335ff761b91aecbc4322"
                  },
                  "enaio:creationDate": {
                    "value": "2019-07-10T05:17:36.540Z"
                  },
                  "enaio:lastModifiedBy": {
                    "value": "5d13335ff761b91aecbc4322"
                  },
                  "enaio:lastModificationDate": {
                    "value": "2019-07-10T05:17:36.540Z"
                  },
                  "enaio:versionNumber": {
                    "value": 1
                  },
                  "enaio:tenant": {
                    "value": "1"
                  },
                  "enaio:traceId": {
                    "value": "104f28d8483cfa2b"
                  },
                  "Name": {
                    "value": "my document"
                  }
                },
                "contentStreams": [
                  {
                    "contentStreamId": "3D225275-9DB9-11E9-803D-1D9F613675A9",
                    "archivePath": "1/2019/07/10/",
                    "length": 734357,
                    "mimeType": "image/png",
                    "fileName": "jamesHeadShot.png",
                    "digest": "49887595AAB9A5CF001109D6DB4C3883D65B173E4BD1EE1CCB96550770BBFBA6",
                    "repositoryId": "s3miniowithpath"
                  }
                ]
              }
            ]
          }
</pre></div></li>
	<li>Now that you have sent your first multipart body POST request item to the yuuvis® API you can go back to your 'Get document content by ID' endpoint <a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/get-dms-objects-objectid-contents-file/console">Try It</a> out! <strong>(see figure VI)</strong><br/>
	<image style="width:130vh; height:70vh; margin-top:1%; margin-bottom:2%;"src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/New%20Get%20Start%20folder/DocumentContentByID.png"/></li>
	<li>Use your <strong>“enaio:objectId”</strong> from the response data value <strong>see #8</strong> to make the GET request for your content. This is the id value for the document that you added to your instance. <strong>(see figure VII)</strong>
<br/>
    <image style="width:130vh; height:70vh; margin-top:1%; margin-bottom:2%;"src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/New%20Get%20Start%20folder/ContentIdInput.png"/></li>
    <li>When your ready, hit the send button and you will receive a <strong>200 OK</strong> response status. <strong>(see figure VIII)</strong> Congrats!!! </br>
    <image style="width:130vh; height:70vh; margin-top:1%; margin-bottom:2%;"src="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/New%20Get%20Start%20folder/sendAndResult.png"/></li> 
</li>
<p>Now that you've successfully created your first document object inside of yuuvis<sup>®</sup>, and tested it in the yuuvis<sup>®</sup> developer's portal, you should be ready to jump into testing the other available endpoints. Just like the above example, you'll find plenty of query information to help you along.</br>
<h3>If you get stuck</h3>
<p><strong>Online:</strong> Visit #tech-support at <a href="http://bit.ly/joinyuuvisonslack">http://bit.ly/joinyuuvisonslack</a></p>
<p><strong>At the Hackathon:</strong> Come see one of our experts over at the yuuvis<sup>®</sup>  Help Table</p>
Good Luck!</br>
- The yuuvis<sup>®</sup> Team -</p>
</ol>