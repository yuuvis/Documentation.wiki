<h1>yuuvis<sup>®</sup> API Intro Guide</h1>
<p id="top">Your blueprint to creating customized document management solutions quickly.</p>
<h2>First things first <a href="#top">&uarr;</a></h2>
<ol>
<li style="padding-bottom:1%;">To get started with using the yuuvis API® you will need to add something to your instance. For this we will use the Postman App. If you don't have Postman already installed, you can download it here <a href="https://www.getpostman.com/downloads/" target="_blank">https://www.getpostman.com/downloads/</a><br/></li>
<li>Head over to our GitHub page <a href="https://github.com/yuuvis/Postman">https://github.com/yuuvis/Postman</a>; Fork it and clone it, or simply download the Zip file.<br/></li>
<li>Open Postman and select <i>File | Import</i> to import the repository into your Postman Collection <b>(1)</b>.<br/><br/><img src="https://user-images.githubusercontent.com/52103966/65336224-43434380-dbc6-11e9-9565-abc519207615.png" alt="figure 1"><br/><br/></li>
<li>To make things easier for yourself, you should set up an environment. Select Manage Environments <b>(2)</b> from the settings icon in the top right corner. From there you can name your Managed Environment and add your variables and the values for each <b>(3)</b>. Click the Add button to confirm.<br/><img src="https://user-images.githubusercontent.com/52103966/65337968-7e934180-dbc9-11e9-88f5-c47d0f73176d.png" alt="figure 2"><br/><img src="https://user-images.githubusercontent.com/52103966/65338114-cd40db80-dbc9-11e9-8cd8-dd601ea738c3.png" alt="figure 3"><br/><br/></li>
<li>Now we will set up a multipart POST request, which used for transferring various types of data; this will send over your content body and your metadata body in a single request. Select the "Store one or more documents (POST)" - Post-Object - request. To upload a document, first create two files: Xxx.json (e.g. metadata.json) and content file on your local machine. <br/>The file for the metadata MUST be a JSON file with the suffix ".json", but the other file can be ANY type of file. In the JSON file, enter the following:<b></b><br/><br/>
<div style="border-width: 1px;">
<div><pre>{ 
   "objects":[ 
      { 
         "properties":{ 
            "enaio:objectTypeId":{ 
               "value":"document"
            },
            "Name":{ 
               "value":"my document"
            }
         },
         "contentStreams":[ 
            { 
               "cid":"cid_63apple"
            }
         ]
      }
   ]
}</pre></div></div></li>
<li>Setup your request body with your metadata.json file and your content file <b>(5)</b>.<br/><br/>
    <ul>
        <li>"data" : "select your metadata.json file"</li>
        <li>"cid_63apple" : "select your content file"</li>
    <br/></ul>
cid_63apple is the content ID ("cid": "cid_63apple") in the contentStreams part of the metadata. This content ID appears again below in the multipart request body and represents the content.<br/><br/><img src="https://user-images.githubusercontent.com/52103966/65338326-39234400-dbca-11e9-9ac5-c210e241ec92.png" alt="figure 5"><br/><br/></li>
<li>Finally, click the Send button. You should receive a 200 response and see a response JSON payload similar to the following response data in JSON format. It is directly related to the metadata file that you imported with each object. The "enaio: objectId" is the ID that will be associated with the recently stored object and you can use it for future uses.<br/><br/> 
<div style="border-width: 1px;">
<pre>
{ 
   "objects":[ 
      { 
         "properties":{ 
            "enaio:objectId":{ 
               "value":"8ea46fdd-9aeb-40ff-b6af-6611647db38c"
            },
            "enaio:baseTypeId":{ 
               "value":"enaio:document"
            },
            "enaio:objectTypeId":{ 
               "value":"document"
            },
            "enaio:secondaryObjectTypeIds":{ 
               "value":[ 
                  "enaio:rmDestructionRetention"
               ]
            },
            "enaio:createdBy":{ 
               "value":"5d13335ff761b91aecbc4322"
            },
            "enaio:creationDate":{ 
               "value":"2019-07-10T05:17:36.540Z"
            },
            "enaio:lastModifiedBy":{ 
               "value":"5d13335ff761b91aecbc4322"
            },
            "enaio:lastModificationDate":{ 
               "value":"2019-07-10T05:17:36.540Z"
            },
            "enaio:versionNumber":{ 
               "value":1
            },
            "enaio:tenant":{ 
               "value":"1"
            },
            "enaio:traceId":{ 
               "value":"104f28d8483cfa2b"
            },
            "Name":{ 
               "value":"my document"
            }
         },
         "contentStreams":[ 
            { 
               "contentStreamId":"3D225275-9DB9-11E9-803D-1D9F613675A9",
               "archivePath":"1/2019/07/10/",
               "length":734357,
               "mimeType":"image/jpg",
               "fileName":"tree.jpg",
               "digest":"49887595AAB9A5CF001109D6DB4C3883D65B173E4BD1EE1CCB96550770BBFBA6",
               "repositoryId":"s3miniowithpath"
            }
         ]
      }
   ]
}
</pre></div></li>
<li>Now that you have sent your first multipart body POST request item to the yuuvis® API, you can try a GET (e.g. 'Get document content by ID' endpoint) on something you have posted. <b>(6)</b><br/><br/><img src="https://user-images.githubusercontent.com/52103966/65373005-b658c280-dc77-11e9-9614-6a9df176a831.png" alt="figure 6"><br/><br/></li>
<li>Use your "enaio:objectId" from the response data value (see point 7) to make the GET request for your content. This is the id value for the document that you added to your instance. <b>(7)</b><br/><br/><img src="https://user-images.githubusercontent.com/52103966/65373035-16e7ff80-dc78-11e9-9955-093f4ab710f2.png" alt="figure 7"><br/><br/></li>
<li>When you are ready, click the Send button and you will receive a 200 OK response status as well as the response content you searched for. <b>(8)</b> Congrats!!!<br/><br/><img src="https://user-images.githubusercontent.com/52103966/65373071-9a095580-dc78-11e9-9a38-dd7d6fe105b6.png" alt="figure 8"><br/><br/></li>
</ol>
<br/><p>Now that you've successfully created your first document object inside of yuuvis®, and tested it in the yuuvis<sup>®</sup> developer's portal, you should be ready to jump into testing the other available endpoints. Just like the above example, you'll find plenty of query information to help you along.</p>
<h3>If you get stuck <a href="#top">&uarr;</a></h3>
<p><b>Online:</b> Visit #tech-support at <a href="https://yuuvis.slack.com/join/shared_invite/enQtNTgzOTkwNTQ3OTI2LWZhM2YwNjc1N2IwNmE4NWVkZjc5NzkyMTc0ZTFjOTg0MjFiY2QxZjRjMmI3NzgzNDM0NmQyYTI2ZDI4ZWJmNDQ">http://bit.ly/joinyuuvisonslack</a></p>
<p><b>At the Hackathon:</b> Come see one of our experts over at the yuuvis<sup>®</sup> Help Table</p>
<p>Good Luck!<br/>
<p>- The yuuvis<sup>®</sup> Team -</p>