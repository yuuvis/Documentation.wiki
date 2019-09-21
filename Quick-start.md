<h1>yuuvis<sup>®</sup> API Intro Guide</h1>
<p>Your blueprint to creating customized document management solutions quickly.</p>
<h2>First things first...</h2>
<ol>
	<li style="padding-bottom:1%;">To get started with using the yuuvis API® you will need to add something to your instance, for this we will use the Postman App. If you don't have Postman already, you can download it here <a href="https://www.getpostman.com/downloads/" target="_blank">https://www.getpostman.com/downloads/</a></li><br>
	<li>Next head over to our GitHub page <a href="https://github.com/yuuvis/Postman">https://github.com/yuuvis/Postman</a>; Fork it and Clone it. Or you can simply download the Zip file.</li><br>
<li>Next open Postman and select <i>File | Import</i> to import the repository into your Postman Collection <b>(1)</b>.<br><br><img src="https://user-images.githubusercontent.com/52103966/65336224-43434380-dbc6-11e9-9565-abc519207615.png" alt="figure 1"></li>
<li>To make things easier for yourself you should set-up some an Environment Variable for yourself. Select the Manage Environment <b>(2)</b> button on the top right and select Add on the bottom right; from there you can name your Managed Environment and add your variables and the values for each <b>(3)</b>.<br><img src="https://user-images.githubusercontent.com/52103966/65337968-7e934180-dbc9-11e9-88f5-c47d0f73176d.png" alt="figure 2"><br><img src="https://user-images.githubusercontent.com/52103966/65338114-cd40db80-dbc9-11e9-8cd8-dd601ea738c3.png" alt="figure 3"></li><br>
<li>Now we will be setting up a multipart POST request, used for transferring data of several types; this will send over your content body and your metaData body in a single request. Select the Insert Object POST request. To upload a document, first create two files: Xxx.json (e.g. metadata.json) and content file on you local machine. <br/>The file for the metadata MUST be a JSON file with the suffix ".json", but the other file can be ANY type of file. In the JSON file, enter the following JSON  <b>(4)</b><br><br>
<b>figure 4</b>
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
    <ul>
        </br>
        <li>"data" : "select your metadata.json file"</li>
        <li>"cid_63apple" : "select your content file"</li>
    </ul><br>
cid_63apple - is the Content-ID ("cid": "cid_63apple") in the contentStreams part of the metadata. This Content-ID appears again below in the multipart request body and represents the email content.<br><br><img src="https://user-images.githubusercontent.com/52103966/65338326-39234400-dbca-11e9-9ac5-c210e241ec92.png" alt="figure 5"><br></li>
<li>Finally, click <b>SEND</b>. You should receive a 200 response and see a response JSON payload. Below is the <b>response data</b> which is in JSON format. It is directly related to the metaData file that you imported with each object.  The "enaio: objectId" is the ID that will be associated with the recently stored object and you can use it for future uses.<br><br> 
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
                    "mimeType": "image/jpg",
                    "fileName": "tree.jpg",
                    "digest": "49887595AAB9A5CF001109D6DB4C3883D65B173E4BD1EE1CCB96550770BBFBA6",
                    "repositoryId": "s3miniowithpath"
                  }
                ]
              }
            ]
          }
</pre></div></li>
<li>Now that you have sent your first multipart body POST request item to the yuuvis® API you cantry a GET on something you have posted 'Get document content by ID' endpoint trying it out. <b>(6)</b><br><br><img src="https://user-images.githubusercontent.com/52103966/65373005-b658c280-dc77-11e9-9614-6a9df176a831.png" alt="figure 6"><br></li>
<li>Use your "enaio:objectId" from the response data value see #8 to make the GET request for your content. This is the id value for the document that you added to your instance. <b>(7)</b><br><br><img src="https://user-images.githubusercontent.com/52103966/65373035-16e7ff80-dc78-11e9-9955-093f4ab710f2.png" alt="figure 7"><br></li>.
<li>When you are ready, hit the send button and you will receive a 200 OK response status and as well, the content that you searched for. <b>(8)</b> Congrats!!!<br><br><img src="https://user-images.githubusercontent.com/52103966/65373071-9a095580-dc78-11e9-9a38-dd7d6fe105b6.png" alt="figure 8"><br></li>
</ol>
<br>
<p>Now that you've successfully created your first document object inside of yuuvis®, and tested it in the yuuvis<sup>®</sup> developer's portal, you should be ready to jump into testing the other available endpoints. Just like the above example, you'll find plenty of query information to help you along.</p>
<h3>If you get stuck</h3>
<p><strong>Online:</strong> Visit #tech-support at <a href="http://bit.ly/joinyuuvisonslack">http://bit.ly/joinyuuvisonslack</a></p>
<p><b>At the Hackathon:</b> Come see one of our experts over at the yuuvis<sup>®</sup> Help Table</p>
Good Luck!</br>
- The yuuvis<sup>®</sup> Team -</p>
</ol>