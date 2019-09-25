<h1 id="MultiView">Rendition services endpoints</h1>
<table>
            <tr>
              <td>GET | Get extraction rendition</td>
              <td>... extracts and returns all metadata from the document (object) that matches the objectId parameter.</td>
            </tr>
            <tr>
              <td>GET | Get image rendition</td>
              <td>... generates and returns a PNG file of the content's first page of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</td>
            </tr>
            <tr>
              <td>GET | Get image rendition (specified version)</td>
              <td>... generates and returns a PNG file of the content's first page of version matching the versionNr of the document (object) that matches the objectId parameter. This PNG file is a small preview with the maximum dimensions 256x256.</td>
            </tr>
            <tr>
              <td>GET | Get PDF rendition</td>
              <td>... generates and returns a PDF rendition of the content of the document (object) that matches the objectId parameter.</td>
            </tr>
            <tr>
              <td>GET | Get PDF rendition (specified version)</td>
              <td>... generates and returns a PDF rendition of the content version matching the versionNr of the document (object) that matches the objectId parameter.</td>
            </tr>
            <tr>
              <td>GET | Get text rendition</td>
              <td>... generates and returns a text rendition of the content of the document (object) that matches the objectId parameter.</td>
            </tr>
            <tr>
              <td>GET | Get text rendition (specified version)</td>
              <td>... generates and returns a text rendition of the content version matching the versionNr parameter of the document (object) that matches the objectId parameter.</td>
            </tr>
</table>
&rarr; Read about "<a href="./Rendition-requests" target="_blank">What are Rendition Requests?</a>"<br/>
&rarr; "<a href="https://yuuvis.io/apis//Endpoints/view-api" target="_blank">Try it out ...</a>"