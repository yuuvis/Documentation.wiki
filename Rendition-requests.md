<h1>What are Rendition Requests?</h1>
<p id="top">&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Try it out - API Component "MultiView"</a><br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
<hr/>
<p>yuuvis<sup>®</sup> Ultimate offers methods to generate renditions from uploaded documents (objects). With the methods available, you can render native files into PDFs, PNG thumbnails, plain text, or receive a summary of an object’s rendition information.
<ul>
<li><a href="#RendtitionHowDoesItWork">How does it work?</a></li>
<li><a href="#FileTypes">What file types can be passed into the API</a></li>
<li><a href="#ExtractionService">Extraction service / mapping</a></li>
</ul>

</p>
<h2 id="RendtitionHowDoesItWork">How does it work? <a href="#top">&uarr;</a></h2>
<p>With yuuvis<sup>®</sup> Ultimate, you have different methods to get a rendition or rendition information via an document’s object ID.</p>
<ul>
<li>"<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Get PDF rendition</a>" endpoint (GET …/pdf) | 
    "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Get PDF rendition (specified version)</a>" endpoint (GET …/versions/…/pdf)
<p>This request returns a PDF rendition of the content of the object that matches the object ID you specified in the request.<br/>
    <b>Note:</b> The returned PDF document cannot be displayed within the Azure portal. Please use another tool, such as Postman, to download the PDF rendition file.</p></li>
<li>"<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Get image rendition</a>" endpoint (GET …/slide) | 
    <a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Get image rendition (specified version)</a>" endpoint (GET …/versions/…/slide)
<p>This request returns a PNG rendition of the first page of the content of the object that matches the object ID you specified in the request. This PNG file is a small preview of the document. Its maximum dimensions are 256x256.</p></li>
<li>"<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Get text rendition</a>" endpoint (GET …/text) | 
    "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Get text rendition (specified version)</a>" endpoint (GET …/versions/…/text)
<p>This request returns a text rendition of the content of the object that matches the object ID you specified in the request.</p></li>
<li>"<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-view-api">Get extraction rendition</a>" endpoint (GET …/extract)
<p>This request extracts and returns all metadata from the document (object) that matches the <i>objectId</i> you specified in the request.</p></li>
</ul>
<h3>Responses <a href="#top">&uarr;</a></h3>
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
</table></li>
<!--<p><b>(GET …/info)</b></p>
<p>This request returns a JSON structure containing information about the rendition of the object that matches the object ID you specified in the request. This information includes the rendition’s creation date and time, page count and status, as well as the native file’s mime type.</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;">
        <b>JSON structure</b>
        <pre>{
  "pdf": {
    "status": "successful",
    "created": "2019-03-29T08:10:09+0000",
    "pageCount": 2,
    "mimeType": "application/pdf"
  },
  "document": {
    "mimeType": "application/vnd.openxmlformats-officedocument.wordprocessingml.document"
  }
}</pre>
    </div>
-->
<h2 id=FileTypes>What file types can be passed into the API<a href="#top">&uarr;</a></h2>
<p>...while remaining compatible with the rendering and searching functionalities? </p>
<p>Rendering (rendition) relies on the TextExtractor service, which decides whether or not to create a rendition based on the suffix of a file (i.e. .txt files can be read and re-rendered, whereas .json files will be ignored). Full-text-searching for file contents also works for a limited variety of supported document formats by our content-analyzer service. It determines, based on the content structure, whether full text indexing is possible. The content-analyzer as well as the rendition service can theoretically be configured to accept additional content types ...</p>
<div style="border-width: 1px;">
    <div style="border-bottom-width: 1px;">
        <b>Supported Mimetypes (configuration file of the content-analyzer):</b>
        <pre>
            pdf:
            - '^(application/pdf)'
            text:
            - '^(text/plain)'
            - '^(text/csv)'
            email:
            - '^(application/vnd.ms-outlook)'
            - '^(message/rfc822)'
            office:
            - '^(application/vnd.ms-[^o])'
            - '^(application/vnd.visio)'
            - '^(application/vnd.openxmlformats)'
            - '^(application/rtf)$'
            - '^(application/ms)'
            html:
            - '^(text/html)'
            rtf:
            - '^(application/rtf)$'</pre>
      </div>
</div>

<!--<h2>Which native formats can be rendered? <a href="#top">&uarr;</a></h2>
    <p>The rendition service can convert many different file formats, such as MS Office formats, Outlook e-mails, various image formats, etc.</p>
    <table cellspacing="0">
        <colgroup>
            <col width="600">
            <col width="50">
        </colgroup>
        <thead>
            <tr>
                <th>
                    <p>File format:</p>
                </th>
                <th>Extension</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>
                    <p>Bitmap Graphic</p>
                </td>
                <td>
                    <p>bmp</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Comma-separated values</p>
                </td>
                <td>
                    <p>csv</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Device-Independent Bitmap Graphic</p>
                </td>
                <td>
                    <p>dib</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Word document</p>
                </td>
                <td>
                    <p>doc</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Word document with macros</p>
                </td>
                <td>
                    <p>docm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Word XML document</p>
                </td>
                <td>
                    <p>docx</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Word document template</p>
                </td>
                <td>
                    <p>dot</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Word XML document template with macros</p>
                </td>
                <td>
                    <p>dotm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Word XML document template</p>
                </td>
                <td>
                    <p>dotx</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>AutoCAD drawing</p>
                </td>
                <td>
                    <p>dwg</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Drawing Interchange File Format</p>
                </td>
                <td>
                    <p>dxf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Extended (Enhanced) Windows Metafile Format</p>
                </td>
                <td>
                    <p>emf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Outlook E-mail</p>
                </td>
                <td>
                    <p>eml</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Encapsulated Portable Document Format</p>
                </td>
                <td>
                    <p>epdf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>EclipsePackager Invoice</p>
                </td>
                <td>
                    <p>epi</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Encapsulated PostScript</p>
                </td>
                <td>
                    <p>eps</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Encapsulated PostScript</p>
                </td>
                <td>
                    <p>epsf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Encapsulated PostScript</p>
                </td>
                <td>
                    <p>epsi</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenEXR Bitmap</p>
                </td>
                <td>
                    <p>exr</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Graphics Interchange Format</p>
                </td>
                <td>
                    <p>gif</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Windows Icons</p>
                </td>
                <td>
                    <p>ico</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Joint Photographic Experts Group</p>
                </td>
                <td>
                    <p>jpg</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Project</p>
                </td>
                <td>
                    <p>mpp</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Multipage TIFF Bitmap</p>
                </td>
                <td>
                    <p>mpt</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Microsoft Exchange mail document</p>
                </td>
                <td>
                    <p>msg</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenDocument (Ver&#160;2) Graphics Document</p>
                </td>
                <td>
                    <p>odg</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenDocument (Ver&#160;2) Presentation</p>
                </td>
                <td>
                    <p>odp</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenDocument (Ver&#160;2) Spreadsheet</p>
                </td>
                <td>
                    <p>ods</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenDocument (Ver&#160;2) Text Document</p>
                </td>
                <td>
                    <p>odt</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Portable Bitmap Graphic</p>
                </td>
                <td>
                    <p>pbm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Picture Exchange</p>
                </td>
                <td>
                    <p>pcx</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Portable Document Format</p>
                    <p>If multiple PDF files are maintained in one archive file, then permission to copy <br/>content must be set for all PDF files in the PDF security settings.</p>
                </td>
                <td>
                    <p>pdf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Portable Network Graphics</p>
                </td>
                <td>
                    <p>png</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Portable Anymap</p>
                </td>
                <td>
                    <p>pnm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>PowerPoint Templates</p>
                </td>
                <td>
                    <p>pot</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Presentation template with macros</p>
                </td>
                <td>
                    <p>potm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Presentation template</p>
                </td>
                <td>
                    <p>potx</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS PowerPoint slideshow</p>
                </td>
                <td>
                    <p>pps</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS PowerPoint slideshow with macros</p>
                </td>
                <td>
                    <p>ppsm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS PowerPoint XML slideshow</p>
                </td>
                <td>
                    <p>ppsx</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS PowerPoint presentation</p>
                </td>
                <td>
                    <p>ppt</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS PowerPoint presentation with macros</p>
                </td>
                <td>
                    <p>pptm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS PowerPoint XML presentation</p>
                </td>
                <td>
                    <p>pptx</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Post Script</p>
                </td>
                <td>
                    <p>ps</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Post Script Level&#160;2</p>
                </td>
                <td>
                    <p>ps2</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Post Script Level&#160;3</p>
                </td>
                <td>
                    <p>ps3</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Photoshop Document</p>
                </td>
                <td>
                    <p>psd</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Pyramid Encoded TIFF</p>
                </td>
                <td>
                    <p>ptif</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Rich Text Format</p>
                </td>
                <td>
                    <p>rtf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Scalable Vector Graphics</p>
                </td>
                <td>
                    <p>svg</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Compressed Scalable Vector Graphics</p>
                </td>
                <td>
                    <p>svgz</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenOffice Spreadsheet</p>
                </td>
                <td>
                    <p>sxc</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenOffice Presentation</p>
                </td>
                <td>
                    <p>sxi</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>OpenOffice Text</p>
                </td>
                <td>
                    <p>sxw</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Visio Drawing</p>
                </td>
                <td>
                    <p>vsd</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Visio Smartshape</p>
                </td>
                <td>
                    <p>vss</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Visio Template</p>
                </td>
                <td>
                    <p>vst</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Wireless Bitmap File Format</p>
                </td>
                <td>
                    <p>wbmp</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Windows Metafile</p>
                </td>
                <td>
                    <p>wmf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Works Word Processor</p>
                </td>
                <td>
                    <p>wps</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>X Bitmap Graphic</p>
                </td>
                <td>
                    <p>xbm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>Gimp eXperimental Computing Facility</p>
                </td>
                <td>
                    <p>xcf</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Excel Binary File Format</p>
                </td>
                <td>
                    <p>xls</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Excel Binary Workbook with macros</p>
                </td>
                <td>
                    <p>xlsb</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Excel template with macros</p>
                </td>
                <td>
                    <p>xlsm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Excel Workbook</p>
                </td>
                <td>
                    <p>xlsx</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Excel Template</p>
                </td>
                <td>
                    <p>xlt</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Excel workbook with macros</p>
                </td>
                <td>
                    <p>xltm</p>
                </td>
            </tr>
            <tr>
                <td>
                    <p>MS Excel Template</p>
                </td>
                <td>
                    <p>xltx</p>
                </td>
            </tr>
            <tr>
                <td class="TableStyle-e_alternate-rows-BodyB-Column1-Darker">
                    <p>Extensible Markup Language</p>
                </td>
                <td class="TableStyle-e_alternate-rows-BodyA-Column1-Darker">
                    <p>xml</p>
                </td>
            </tr>
        </tbody>
    </table>
-->
<h2 id="ExtractionService">Extraction service <a href="#top">&uarr;</a></h2>
<p id="Extractionservice-MappingvonEXIF/XMPMetadatenaufgemeinsameOSTags">The extraction service can read out XMP, EXIF and other data from media and Office files. This data is then mapped to OS tags and standardized.</p>
<ul>
    <li><a href="#Extractionservice-Media-undOffice-Dateien">Media and Office Files</a></li>
    <li><a href="#Extractionservice-Emails">E-Mails</a></li>
    <li><a href="#Extractionservice-ErläuterungderE-MailAdressformate">Description of E-mail Address Formats</a></li>
    <li><a href="#Extractionservice-KonfigurationderMapping-Liste">Configuring the Mapping List</a></li>
</ul>
<h3 id="Extractionservice-Media-undOffice-Dateien">Media and Office Files <a href="#top">&uarr;</a></h3>
<div>
    <table style="border-collapse: separate; border-spacing: 5px 30px">
        <colgroup>
            <col style="width: 410.0px;" />
            <col style="width: 461.0px;" />
            <col style="width: 425.0px;" />
            <col style="width: 418.0px;" />
        </colgroup>
        <tbody>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Title(Typangabe[String]):">Mapping to OS:Title <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Subject(Typangabe[String]):">Mapping to OS:Subject <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Keywords(Typangabe[Sequence]):">Mapping to OS:Keywords <br/>(type
                        [sequence]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Comments(Typangabe[Sequence]):">Mapping to OS:Comments <br/>(type
                        [sequence]):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:Title</code></li>
                        <li><code>XML:Title</code></li>
                        <li><code>PDF:Title</code></li>
                        <li><code>XMP-pdf:Title</code></li>
                        <li><code>XMP-dc:Title</code></li>
                        <li><code>IFD0:XPTitle</code></li>
                        <li><code>PNG:Title</code></li>
                        <li><code>XMP-PixelLive:Title</code></li>
                        <li><code>PostScript:Title</code></li>
                        <li><code>XMP-xmp:Title</code></li>
                        <li><code>Microsoft:Title</code></li>
                        <li><code>ASF:Title</code></li>
                        <li><code>Vorbis:Title</code></li>
                        <li><code>Matroska:Title</code></li>
                        <li><code>ID3:Title</code></li>
                        <li><code>QuickTime:Title</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:Subject</code></li>
                        <li><code>PDF:Subject</code></li>
                        <li><code>XMP-pdf:Subject</code></li>
                        <li><code>XMP-dc:Subject</code></li>
                        <li><code>XMP-xmpMM:Subject</code></li>
                        <li><code>IFD0:XPSubject</code></li>
                        <li><code>PostScript:Subject</code></li>
                        <li><code>Microsoft:Subject</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:Keywords</code></li>
                        <li><code>XML:Keywords</code></li>
                        <li><code>PDF:Keywords</code></li>
                        <li><code>XMP-pdf:Keywords</code></li>
                        <li><code>IFD0:XPKeywords</code></li>
                        <li><code>XMP-acdsee:Keywords</code></li>
                        <li><code>PostScript:Keywords</code></li>
                        <li><code>IPTC:Keywords</code></li>
                        <li><code>XMP-xmp:Keywords</code></li>
                        <li><code>QuickTime:Keywords</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:Comments</code></li>
                        <li><code>ExifIFD:UserComment</code></li>
                        <li><code>XML:Comment</code></li>
                        <li><code>XMP-exif:UserComment</code></li>
                        <li><code>File:Comment</code></li>
                        <li><code>IFD0:XPComment</code></li>
                        <li><code>PNG:Comment</code></li>
                        <li><code>XMP-PixelLive:Comments</code></li>
                        <li><code>Microsoft:Comment</code></li>
                        <li><code>Vorbis:Comment</code></li>
                        <li><code>AIFF:Comment</code></li>
                        <li><code>ID3:Comments</code></li>
                        <li><code>QuickTime:Comment</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:LastModifiedBy(Typangabe[String]):">Mapping to
                        OS:LastModifiedBy <br/>(type [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:CreateDate(Typangabe[Date]):">Mapping to OS:CreateDate <br/>(type
                        [date]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:ModifyDate(Typangabe[Date]):">Mapping to OS:ModifyDate <br/>(type
                        [date]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:PageCount(Typangabe[Integer]):">Mapping to OS:PageCount<br/>
                        (type [integer]):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:LastModifiedBy</code></li>
                        <li><code>XML:LastModifiedBy</code></li>
                        <li><code>Microsoft:ModifiedBy</code></li>
                        <li><code>ASF:ModifiedBy</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:CreateDate</code></li>
                        <li><code>ExifIFD:CreateDate</code></li>
                        <li><code>XML:CreateDate</code></li>
                        <li><code>PDF:CreateDate</code></li>
                        <li><code>XMP-pdf:CreationDate</code></li>
                        <li><code>File:CreateDate</code></li>
                        <li><code>System:FileCreateDate</code></li>
                        <li><code>PNG:CreateDate</code></li>
                        <li><code>XMP-photoshop:DateCreated</code></li>
                        <li><code>PostScript:CreateDate</code></li>
                        <li><code>IPTC:DateCreated</code></li>
                        <li><code>XMP-xmp:CreateDate</code></li>
                        <li><code>Microsoft:DateCreated</code></li>
                        <li><code>Flash:CreateDate</code></li>
                        <li><code>QuickTime:CreateDate</code></li>
                        <li><code>QuickTime:CreationDate</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:ModifyDate</code></li>
                        <li><code>XML:ModifyDate</code></li>
                        <li><code>PDF:ModifyDate</code></li>
                        <li><code>XMP-pdf:ModDate</code></li>
                        <li><code>System:FileModifyDate</code></li>
                        <li><code>IFD0:ModifyDate</code></li>
                        <li><code>PNG:ModDate</code></li>
                        <li><code>PostScript:ModifyDate</code></li>
                        <li><code>XMP-xmp:ModifyDate</code></li>
                        <li><code>Microsoft:DateModified</code></li>
                        <li><code>QuickTime:ModifyDate</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:Pages</code></li>
                        <li><code>XML:Pages</code></li>
                        <li><code>PDF:PageCount</code></li>
                        <li><code>PostScript:Pages</code></li>
                        <li><code>Microsoft:Pages</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:ImageWidth(Typangabe[Integer]):">Mapping to OS:ImageWidth<br/>
                        (type [integer]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:ImageHeight(Typangabe[Integer]):">Mapping to OS:ImageHeight<br/>
                        (type [integer]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Author(Typangabe[String]):">Mapping to OS:Author <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:CodePage(Typangabe[String]):">Mapping to OS:CodePage <br/>(type
                        [string]):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:ImageWidth</code></li>
                        <li><code>File:ImageWidth</code></li>
                        <li><code>ExifIFD:ExifImageWidth</code></li>
                        <li><code>ExifIFD:ImageWidth</code></li>
                        <li><code>Track*:ImageWidth</code></li>
                        <li><code>XMP-exif:ExifImageWidth</code></li>
                        <li><code>File:ImageWidth</code></li>
                        <li><code>XMP-tiff:ImageWidth</code></li>
                        <li><code>Photoshop:ImageWidth</code></li>
                        <li><code>IFD0:ImageWidth</code></li>
                        <li><code>BMP:ImageWidth</code></li>
                        <li><code>PNG:ImageWidth</code></li>
                        <li><code>XMP-svg:ImageWidth</code></li>
                        <li><code>IPTC:IPTCImageWidth</code></li>
                        <li><code>XMP-xmp:PageImageWidth</code></li>
                        <li><code>XMP-tiff:ImageWidth</code></li>
                        <li><code>MPEG:ImageWidth</code></li>
                        <li><code>Flash:ImageWidth</code></li>
                        <li><code>ASF:ImageWidth</code></li>
                        <li><code>Theora:ImageWidth</code></li>
                        <li><code>Matroska:ImageWidth</code></li>
                        <li><code>H264:ImageWidth</code></li>
                        <li><code>QuickTime:SourceImageWidth</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:ImageHeight</code></li>
                        <li><code>ExifIFD:ExifImageHeight</code></li>
                        <li><code>ExifIFD:ImageHeight</code></li>
                        <li><code>Track*:ImageHeight</code></li>
                        <li><code>XMP-exif:ExifImageHeight</code></li>
                        <li><code>File:ImageHeight</code></li>
                        <li><code>XMP-tiff:ImageHeight</code></li>
                        <li><code>Photoshop:ImageHeight</code></li>
                        <li><code>IFD0:ImageHeight</code></li>
                        <li><code>BMP:ImageHeight</code></li>
                        <li><code>PNG:ImageHeight</code></li>
                        <li><code>XMP-svg:ImageHeight</code></li>
                        <li><code>IPTC:IPTCImageHeight</code></li>
                        <li><code>XMP-xmp:PageImageHeight</code></li>
                        <li><code>XMP-tiff:ImageHeight</code></li>
                        <li><code>MPEG:ImageHeight</code></li>
                        <li><code>Flash:ImageHeight</code></li>
                        <li><code>ASF:ImageHeight</code></li>
                        <li><code>Theora:ImageHeight</code></li>
                        <li><code>Matroska:ImageHeight</code></li>
                        <li><code>H264:ImageHeight</code></li>
                        <li><code>QuickTime:SourceImageHeight</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:Author</code></li>
                        <li><code>XML:Author</code></li>
                        <li><code>PDF:Author</code></li>
                        <li><code>XMP-pdf:Author</code></li>
                        <li><code>IFD0:XPAuthor</code></li>
                        <li><code>PNG:Author</code></li>
                        <li><code>XMP-acdsee:Author</code></li>
                        <li><code>XMP-PixelLive:Author</code></li>
                        <li><code>PostScript:Author</code></li>
                        <li><code>XMP-xmp:Author</code></li>
                        <li><code>Microsoft:Author</code></li>
                        <li><code>ASF:Author</code></li>
                        <li><code>AIFF:Author</code></li>
                        <li><code>QuickTime:Author</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:CodePage</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Creator(Typangabe[String]):">Mapping to OS:Creator <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Description(Typangabe[String]):">Mapping to OS:Description<br/>
                        (type [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:FileSize(Typangabe[Integer]):">Mapping to OS:FileSize <br/>(type
                        [integer]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:FileType(Typangabe[String]):">Mapping to OS:FileType <br/>(type
                        [string]):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>PDF:Creator</code></li>
                        <li><code>XMP-pdf:Creator</code></li>
                        <li><code>XMP-dc:Creator</code></li>
                        <li><code>File:Creator</code></li>
                        <li><code>PostScript:Creator</code></li>
                        <li><code>Microsoft:Creator</code></li>
                        <li><code>Flash:CreatedBy</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-dc:Description</code></li>
                        <li><code>File:Image*Description</code></li>
                        <li><code>IFD0:ImageDescription</code></li>
                        <li><code>PNG:Description</code></li>
                        <li><code>XMP-xmp:Description</code></li>
                        <li><code>XMP-tiff:ImageDescription</code></li>
                        <li><code>Microsoft:Description</code></li>
                        <li><code>ASF:Description</code></li>
                        <li><code>Vorbis:Description</code></li>
                        <li><code>QuickTime:Description</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>System:FileSize</code></li>
                        <li><code>Microsoft:FileSize</code></li>
                        <li><code>ASF:FileSize</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>File:FileType</code></li>
                        <li><code>Microsoft:FileType</code></li>
                        <li><code>ID3:FileType</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MimeType(Typangabe[String]):">Mapping to OS:MimeType <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:ColorType(Typangabe[String]):">Mapping to OS:ColorType <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Artist(Typangabe[String]):">Mapping to OS:Artist <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:BitsPerSample(Typangabe[Integer]):">Mapping to
                        OS:BitsPerSample<br/> (type [integer]):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>File:MIMEType</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>PNG:ColorType</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-tiff:Artist</code></li>
                        <li><code>IFD0:Artist</code></li>
                        <li><code>PNG:Artist</code></li>
                        <li><code>XMP-tiff:Artist</code></li>
                        <li><code>Microsoft:Artist</code></li>
                        <li><code>ASF:AlbumArtist</code></li>
                        <li><code>Vorbis:Artist</code></li>
                        <li><code>ID3:Artist</code></li>
                        <li><code>QuickTime:Artist</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>File:BitsPerSample</code></li>
                        <li><code>XMP-tiff:BitsPerSample</code></li>
                        <li><code>IFD0:BitsPerSample</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Compression(Typangabe[String]):">Mapping to OS:Compression<br/>
                        (type [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:PhotometricInterpretation(keineTypangabe):">Mapping to
                        OS:PhotometricInterpretation <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Orientation(Typangabe[String]):">Mapping to OS:Orientation<br/>
                        (type [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Copyright(Typangabe[String]):">Mapping to OS:Copyright<br/> (type
                        [string]):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>File:Compression</code></li>
                        <li><code>XMP-tiff:Compression</code></li>
                        <li><code>IFD0:Compression</code></li>
                        <li><code>BMP:Compression</code></li>
                        <li><code>PNG:Compression</code></li>
                        <li><code>XMP-tiff:Compression</code></li>
                        <li><code>QuickTime:Compression</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-tiff:PhotometricInterpretation</code></li>
                        <li><code>IFD0:PhotometricInterpretation</code></li>
                        <li><code>XMP-tiff:PhotometricInterpretation</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:SpatialOrientation</code></li>
                        <li><code>File:Orientation</code></li>
                        <li><code>XMP-tiff:Orientation</code></li>
                        <li><code>IFD0:Orientation</code></li>
                        <li><code>IPTC:ImageOrientation</code></li>
                        <li><code>XMP-tiff:Orientation</code></li>
                        <li><code>Microsoft:Orientation</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>FlashPix:Copyright</code></li>
                        <li><code>XML:Copyright</code></li>
                        <li><code>XMP-pdf:Copyright</code></li>
                        <li><code>File:Copyright</code></li>
                        <li><code>XMP-tiff:Copyright</code></li>
                        <li><code>Photoshop:CopyrightFlag</code></li>
                        <li><code>IFD0:Copyright</code></li>
                        <li><code>PNG:Copyright</code></li>
                        <li><code>XMP-PixelLive:Copyright</code></li>
                        <li><code>PostScript:Copyright</code></li>
                        <li><code>XMP-tiff:Copyright</code></li>
                        <li><code>Microsoft:Copyright</code></li>
                        <li><code>ASF:Copyright</code></li>
                        <li><code>Vorbis:Copyright</code></li>
                        <li><code>AIFF:Copyright</code></li>
                        <li><code>ID3:Copyright</code></li>
                        <li><code>QuickTime:Copyright</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:CameraLabel(Typangabe[String]):">Mapping to OS:CameraLabel<br/>
                        (type[string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSVersionID(keineTypangabe):">Mapping to OS:GPSVersionID<br/>
                        (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSLatitudeRef(keineTypangabe):">Mapping to
                        OS:GPSLatitudeRef<br/> (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSLatitude(keineTypangabe):">Mapping to OS:GPSLatitude <br/>(no
                        type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>IFD0:CameraLabel</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSVersionID</code></li>
                        <li><code>GPS:GPSVersionID</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>GPS:GPSLatitudeRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XML:GPSLatitude</code></li>
                        <li><code>XMP-exif:GPSLatitude</code></li>
                        <li><code>GPS:GPSLatitude</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSLongitudeRef(keineTypangabe):">Mapping to
                        OS:GPSLongitudeRef <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSAltitudeRef(keineTypangabe):">Mapping to
                        OS:GPSAltitudeRef <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSAltitude(keineTypangabe):">Mapping to OS:GPSAltitude <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSTimeStamp(keineTypangabe):">Mapping to OS:GPSTimeStamp<br/>
                        (no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>GPS:GPSLongitudeRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSAltitudeRef</code></li>
                        <li><code>GPS:GPSAltitudeRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSAltitude</code></li>
                        <li><code>GPS:GPSAltitude</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>GPS:GPSTimeStamp</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSSatellites(keineTypangabe):">Mapping to OS:GPSSatellites<br/>
                        (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSStatus(keineTypangabe):">Mapping to OS:GPSStatus <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSMeasureMode(keineTypangabe):">Mapping to
                        OS:GPSMeasureMode <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDOP(keineTypangabe):">Mapping to OS:GPSDOP <br/>(no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSSatellites</code></li>
                        <li><code>GPS:GPSSatellites</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSStatus</code></li>
                        <li><code>GPS:GPSStatus</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>GPS:GPSMeasureMode</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDOP</code></li>
                        <li><code>GPS:GPSDOP</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSSpeedRef(keineTypangabe):">Mapping to OS:GPSSpeedRef <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSSpeed(keineTypangabe):">Mapping to OS:GPSSpeed <br/>(no type):
                    </p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSTrackRef(keineTypangabe):">Mapping to OS:GPSTrackRef <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSTrack(keineTypangabe):">Mapping to OS:GPSTrack<br/> (no type):
                    </p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSSpeedRef</code></li>
                        <li><code>GPS:GPSSpeedRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSSpeed</code></li>
                        <li><code>GPS:GPSSpeed</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSTrackRef</code></li>
                        <li><code>GPS:GPSTrackRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSTrack</code></li>
                        <li><code>GPS:GPSTrack</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSImgDirectionRef(keineTypangabe):">Mapping to
                        OS:GPSImgDirectionRef <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSImgDirection(keineTypangabe):">Mapping to
                        OS:GPSImgDirection <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSMapDatum(keineTypangabe):">Mapping to OS:GPSMapDatum <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestLatitudeRef(keineTypangabe):">Mapping to
                        OS:GPSDestLatitudeRef<br/> (no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSImgDirectionRef</code></li>
                        <li><code>GPS:GPSImgDirectionRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSImgDirection</code></li>
                        <li><code>GPS:GPSImgDirection</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XML:GPSMapDatum</code></li>
                        <li><code>XMP-exif:GPSMapDatum</code></li>
                        <li><code>GPS:GPSMapDatum</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>GPS:GPSDestLatitudeRef</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestLatitude(keineTypangabe):">Mapping to
                        OS:GPSDestLatitude <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestLongitudeRef(keineTypangabe):">Mapping to
                        OS:GPSDestLongitudeRef <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestLongitude(keineTypangabe):">Mapping to
                        OS:GPSDestLongitude <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestBearingRef(keineTypangabe):">Mapping to
                        OS:GPSDestBearingRef <br/>(no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDestLatitude</code></li>
                        <li><code>GPS:GPSDestLatitude</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>GPS:GPSDestLongitudeRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDestLongitude</code></li>
                        <li><code>GPS:GPSDestLongitude</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDestBearingRef</code></li>
                        <li><code>GPS:GPSDestBearingRef</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestBearing(keineTypangabe):">Mapping to
                        OS:GPSDestBearing<br/> (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestDistance(keineTypangabe):">Mapping to
                        OS:GPSDestDistance <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSProcessingMethod(keineTypangabe):">Mapping to
                        OS:GPSProcessingMethod <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSArealInformation(keineTypangabe):">Mapping to
                        OS:GPSArealInformation<br/> (no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDestBearing</code></li>
                        <li><code>GPS:GPSDestBearing</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDestDistance</code></li>
                        <li><code>GPS:GPSDestDistance</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSProcessingMethod</code></li>
                        <li><code>GPS:GPSProcessingMethod</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSArealInformation</code></li>
                        <li><code>GPS:GPSArealInformation</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDateStamp(keineTypangabe):">Mapping to OS:GPSDateStamp
                    <br/> (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDifferential(keineTypangabe):">Mapping to
                        OS:GPSDifferential <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSHPositioningError(keineTypangabe):">Mapping to
                        OS:GPSHPositioningError<br/> (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSAreaInformation(keineTypangabe):">Mapping to
                        OS:GPSAreaInformation<br/> (no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>GPS:GPSDateStamp</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDifferential</code></li>
                        <li><code>GPS:GPSDifferential</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSHPositioningError</code></li>
                        <li><code>GPS:GPSHPositioningError</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSAreaInformation</code></li>
                        <li><code>GPS:GPSAreaInformation</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDestDistanceRef(keineTypangabe):">Mapping to
                        OS:GPSDestDistanceRef <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSLongitude(keineTypangabe):">Mapping to OS:GPSLongitude
                    <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:GPSDateTime(keineTypangabe):">Mapping to OS:GPSDateTime <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Genre(Typangabe[String]):">Mapping to OS:Genre <br/>(type
                        [string]):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDestDistanceRef</code></li>
                        <li><code>GPS:GPSDestDistanceRef</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XML:GPSLongitude</code></li>
                        <li><code>XMP-exif:GPSLongitude</code></li>
                        <li><code>GPS:GPSLongitude</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-exif:GPSDateTime</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>XMP-PixelLive:Genre</code></li>
                        <li><code>Microsoft:Genre</code></li>
                        <li><code>ASF:Genre</code></li>
                        <li><code>Vorbis:Genre</code></li>
                        <li><code>ID3:Genre</code></li>
                        <li><code>QuickTime:Genre</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:FrameRate(Typangabe[Integer]):">Mapping to OS:FrameRate<br/>
                        (type [integer]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:AudioFormat(keineTypangabe):">Mapping to OS:AudioFormat <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Bitrate(keineTypangabe):">Mapping to OS:Bitrate <br/>(no type):
                    </p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:AudioBitrate(keineTypangabe):">Mapping to OS:AudioBitrate<br/>
                        (no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>IFD0:FrameRate</code></li>
                        <li><code>Microsoft:FrameRate</code></li>
                        <li><code>MPEG:FrameRate</code></li>
                        <li><code>Flash:FrameRate</code></li>
                        <li><code>ASF:VideoFrameRate</code></li>
                        <li><code>Theora:FrameRate</code></li>
                        <li><code>Matroska:FrameRate</code></li>
                        <li><code>H264:VideoFrameRate</code></li>
                        <li><code>QuickTime:VideoFrameRate</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Microsoft:AudioFormat</code></li>
                        <li><code>QuickTime:AudioFormat</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Microsoft:Bitrate</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Microsoft:AudioBitrate</code></li>
                        <li><code>Flash:AudioBitrate</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Duration(keineTypangabe):">Mapping to OS:Duration<br/> (no type):
                    </p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:VideoCompression(keineTypangabe):">Mapping to
                        OS:VideoCompression <br/>(no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:AspectRatio(keineTypangabe):">Mapping to OS:AspectRatio <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:AudioLayer(keineTypangabe):">Mapping to OS:AudioLayer <br/>(no
                        type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Microsoft:Duration</code></li>
                        <li><code>Flash:Duration</code></li>
                        <li><code>ASF:Duration</code></li>
                        <li><code>Matroska:Duration</code></li>
                        <li><code>ID3:Duration</code></li>
                        <li><code>QuickTime:Duration</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Microsoft:VideoCompression</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Photoshop:PixelAspectRatio</code></li>
                        <li><code>MPEG:AspectRatio</code></li>
                        <li><code>Theora:PixelAspectRatio</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>MPEG:AudioLayer</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:SampleRate(keineTypangabe):">Mapping to OS:SampleRate <br/>(no
                        type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:VideoBitrate(keineTypangabe):">Mapping to OS:VideoBitrate
                    <br/> (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:VideoEncoding(keineTypangabe):">Mapping to OS:VideoEncoding<br/>
                        (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:AudioSampleRate(keineTypangabe):">Mapping to
                        OS:AudioSampleRate<br/> (no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>MPEG:SampleRate</code></li>
                        <li><code>Vorbis:SampleRate</code></li>
                        <li><code>AIFF:SampleRate</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>MPEG:VideoBitrate</code></li>
                        <li><code>Flash:VideoBitrate</code></li>
                        <li><code>Theora:NominalVideoBitrate</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Flash:VideoEncoding</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Flash:AudioSampleRate</code></li>
                        <li><code>ASF:AudioSampleRate</code></li>
                        <li><code>QuickTime:AudioSampleRate</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:AudioEncoding(keineTypangabe):">Mapping to OS:AudioEncoding<br/>
                        (no type):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Album(Typangabe[String]):">Mapping to OS:Album <br/>(type
                        [string]):</p>
                </th>
                <th class="highlight-blue confluenceTh" colspan="2" data-highlight-colour="blue">
                    <p id="Extractionservice-AbbildungaufOS:Track(keineTypangabe):">Mapping to OS:Track <br/>(no type):</p>
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>Flash:AudioEncoding</code></li>
                        <li><code>ASF:AudioCodecName</code></li>
                    </ul>
                </td>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>ASF:AlbumTitle</code></li>
                        <li><code>Vorbis:Album</code></li>
                        <li><code>ID3:Album</code></li>
                        <li><code>QuickTime:Album</code></li>
                    </ul>
                </td>
                <td colspan="2" style="vertical-align:top">
                    <ul>
                        <li><code>ASF:Track</code></li>
                        <li><code>Vorbis:TrackNumber</code></li>
                        <li><code>Matroska:TrackNumber</code></li>
                        <li><code>ID3:Track</code></li>
                        <li><code>QuickTime:Track</code></li>
                    </ul>
                </td>
            </tr>
        </tbody>
    </table>
</div>
<h3 id="Extractionservice-Emails">E-Mails <a href="#top">&uarr;</a></h3>
<div>
    <table style="border-collapse: separate; border-spacing: 5px 30px">
        <colgroup>
            <col />
            <col />
            <col />
            <col />
        </colgroup>
        <tbody>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Subject(Typangabe[String]):.1">Mapping to OS:Subject <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:Title(Typangabe[String]):.1">Mapping to OS:Title <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailBody(Typangabe[String]):">Mapping to OS:MailBody <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailFrom(Typangabe[String]):">Mapping to OS:MailFrom<br/>(type
                        [string]):</p>
                </th>
            </tr>
            <tr>
                <td style="vertical-align:top">
                    <ul>
                        <li><code><code>dc:title</code></code>
                        </li>
                        <li><code><code>title</code></code>
                        </li>
                        <li><code><code>dc:description</code></code>
                        </li>
                        <li><code>subject</code></li>
                    </ul>
                    <p>Use OS:Subject for a mapping to the subject of an e-mail.</p>
                    <p>If you change the subject of this e-mail in the client, this field makes sure that the change is applied.</p>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>subject</code></li>
                    </ul>
                    <p>The OS:Title tag contains the title of the conversation.</p>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li>Contains the e-mail body. <br />EML, IMA and MSG are currently supported.</li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>From:RFC822</code></li>
                        <li><code>From:RFC822Ex</code></li>
                        <li><code>From:NameOnly</code></li>
                        <li><code>From</code></li>
                        <li><code>Message-From</code></li>
                        <li><code>meta:author</code></li>
                        <li><code>dc:creator</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailTo(Typangabe[String]):">Mapping to OS:MailTo <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailCc(Typangabe[String]):">Mapping to OS:MailCc
                    <br/>(type [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailBcc(Typangabe[String]):">Mapping to OS:MailBcc <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MimeType(Typangabe[String]):.1">Mapping to OS:MimeType <br/>(type
                        [string]):</p>
                </th>
            </tr>
            <tr>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>To:RFC822</code></li>
                        <li><code>To:RFC822Ex</code></li>
                        <li><code>To:NameOnly</code></li>
                        <li><code>To</code></li>
                        <li><code>Message-To</code></li>
                        <li><code>Message-Recipient-Address</code></li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>CC:RFC822</code></li>
                        <li><code>CC:RFC822Ex</code></li>
                        <li><code>CC:NameOnly</code></li>
                        <li><code>CC</code></li>
                        <li><code>Message-Cc</code></li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>Bcc:RFC822</code></li>
                        <li><code>Bcc:RFC822Ex</code></li>
                        <li><code>Bcc:NameOnly</code></li>
                        <li><code>Bcc</code></li>
                        <li><code>Message-Bcc</code></li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>Content-Type</code></li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailType(Typangabe[String]):">Mapping to OS:MailType<br/> (type
                        [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailDate(Typangabe[Date]):">Mapping to OS:MailDate <br/>(type
                        [date]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailAttachments(Typangabe[String]):">Mapping to
                        OS:MailAttachments<br/> (type [string]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MailAttachmentsText(Typangabe[String]):">Mapping
                        to&nbsp;OS:MailAttachmentsText <br/>(type [string]):</p>
                </th>
            </tr>
            <tr>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>Content-Type</code></li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>Creation-Date</code></li>
                        <li><code>meta:creation-date</code></li>
                        <li><code>dcterms:created</code></li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li>Contains all names of attachments, separated by semicolons.</li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li>Contains all texts of attachments that were extracted.</li>
                    </ul>
                </td>
            </tr>
            <tr>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:HasMailAttachments(Typangabe[Boolean]):">Mapping to
                        OS:HasMailAttachments <br/>(type [boolean]):</p>
                </th>
                <th>
                    <p id="Extractionservice-AbbildungaufOS:MessageId(Typangabe[String]):">Mapping to OS:MessageId <br/>(type
                        [string]):</p>
                </th>
                <th>
                    <br />
                </th>
                <th>
                    <br />
                </th>
            </tr>
            <tr>
                <td colspan="1" style="vertical-align:top">
                    <ul>
                        <li><code>hasmailattachments</code></li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <ul>
                        <li><code>Message-ID</code></li>
                    </ul>
                </td>
                <td style="vertical-align:top">
                    <br />
                </td>
                <td style="vertical-align:top">
                    <br />
                </td>
            </tr>
        </tbody>
    </table>
</div>
<h3 id="Extractionservice-ErläuterungderE-MailAdressformate">Description of E-mail Address Formats <a href="#top">&uarr;</a></h3>
<p>For the processing of .msg files, the mappings OS:MailFrom, OS:MailTo, OS:MailCc, OS:MailBcc support different
    formats. All necessary information is extracted from the msg to be able to describe the participating mailboxes in
    the following formats:</p>
<ul>
    <li>RFC822: e-mail address only. Example: user@domain.com</li>
    <li>RFC822Ex: the name in double quotation marks followed by RFC822 in brackets. Example: "Username"
        &lt;user@domain.com&gt;</li>
    <li>NameOnly: only the name without double quotation marks. Example: Username</li>
</ul>
<p>For the processing of .eml files, the above mentioned date are not prefilled and the next position is mapped (e.g.,
    'From' or 'Message-From').</p>
<h3 id="Extractionservice-KonfigurationderMapping-Liste">Configuring the Mapping List <a href="#top">&uarr;</a></h3>
<p>The mapping is configured in the <code>mapping.lst</code> file. You can add further metadata mappings by making
    additional entries in the <code>mapping.lst</code> file. The use of wildcards (*) is permitted. The mapping of
    metadata follows the first-wins principle, i.e. when processing the metadata of media and Office files, for each OS
    tag the value of the first matching metadata is transferred to the tag. A mapping of a single piece of metadata to
    several OS tags can be achieved by making multiple entries for the respective tags.</p>
<p>OS tags can also contain information about the type (notation: [type]). The type can be either
    <code>double, string, date, boolean, integer</code>, or <code>sequence</code>. For OS tags of type
    <code>sequence</code>, all entries mapped to this tag are linked together to a sequence of comma-separated values.
    If no type is specified, the default type is <code>NONE</code>. All resulting entries of OS tags are standardized,
    if possible to do so by automation. I.e., number formats are changed according to the US-English notation, date
    formats are changed to ISO 8601 notation {YYYY-MM-DD}T{hh:mm:ss} {±hh:mm}{Z}.</p>
<p>Mappings are also possible for invoices with attached ZUGFeRD data in XML format. These mappings are configured in
    the zugferdmapping.lst file. XML elements to be mapped are defined using xPath expressions. XML values mapped to a
    ZUGFeRD tag, begin with prefix “FERD:”. Similar to OS tags, the tags can contain type information. The same rules
    apply. Multiple mappings are not permitted for FERD tags (except for type <code>sequence</code>). If a multiple
    mapping exists, no FERD tags are returned for the entire document, because otherwise important invoice data can be
    lost. A multiple mapping results in an error code (<code>FERD:ErrorCode</code>) and error description
    (<code>FERD:ErrorDescription</code>) in the result JSON.</p>