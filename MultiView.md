<h1 id="MultiView">Rendition services endpoints</h1>
<p id="top">&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Try it out - API Component "MultiView"</a><br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a><br/>
&rarr; Read about "<a href="./Rendition-requests">What are Rendition Requests?</a>"</p>
<hr/>
<table>
            <tr>
              <td width=5%>GET</td>
			  <td width=20%>PDF rendition <br/>(specified version)</td>
              <td width=75%>... generates and returns a PDF rendition of the content version matching the versionNr of the document (object) that matches the objectId parameter.<br/><code>.../dms-view/objects/{objectId}/versions/{versionNr}/contents/renditions/pdf</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Pdf-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Rendition-PDF-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-PDF-Version">Java call</a></td>
            </tr>
			<tr>
              <td>GET</td>
			  <td>Text rendition <br/>(specified version)</td>
              <td>... generates and returns a text rendition of the content version matching the versionNr parameter of the document (object) that matches the objectId parameter.<br/><code>.../dms-view/objects/{objectId}/versions/{versionNr}/contents/renditions/text</code><br/><code>.../dms-view/objects/{objectId}/versions/{versionNr}/contents/renditions/pdf</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Text-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Rendition-Text-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Text-Version">Java call</a></td>
            </tr>
			<tr>
              <td>GET</td>
			  <td>Image rendition <br/>(specified version)</td>
              <td>... generates and returns a PNG file of the content's first page of version matching the versionNr of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.<br/><code>.../dms-view/objects/{objectId}/versions/{versionNr}/contents/renditions/slide</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Slide-Version">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Rendition-Slide-Version">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Slide-Version">Java call</a></td>
            </tr>
			<tr>
              <td>GET</td>
              <td>Image rendition</td>
              <td>... generates and returns a PNG file of the content's first page of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.<br/><code>.../dms-view/objects/{objectId}/contents/renditions/slide</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Slide">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Rendition-Slide">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Slide">Java call</a></td>
            </tr>
           <tr>
              <td>GET</td>
			  <td>Extraction rendition</td>
              <td>... extracts and returns all metadata from the document (object) that matches the objectId parameter.<br/><code>.../dms-view/objects/{objectId}/contents/renditions/extract</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Extract">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Rendition-Extract">Java Script call</a> </td>
            </tr>			
			<tr>
              <td>GET</td>
              <td>Text rendition</td>
              <td>... generates and returns a text rendition of the content of the document (object) that matches the objectId parameter.<br/><code>.../dms-view/objects/{objectId}/contents/renditions/text</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Text">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Rendition-Text">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-Text">Java call</a></td>
            </tr>
			<tr>
              <td>GET</td>
              <td>PDF rendition</td>
              <td>... generates and returns a PDF rendition of the content of the document (object) that matches the objectId parameter.<br/><code>.../dms-view/objects/{objectId}/contents/renditions/pdf</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-PDF">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Rendition-PDF">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Rendition-PDF">Java call</a></td>
            </tr>
</table>