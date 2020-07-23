<p><font color="red"><b>Important</b></font> &rarr; <a href="./Breaking-Changes">Please check out the breaking changes as of 13th December 2019</a></p>
</hr>
<h1>Schema definition</h1>
<p id="top">Your personal, tenant-specific schema, consists of unchangeable system properties, and the global schema. It determines the attributes and properties that objects must or may have. This basic information provides details about the general structure of the schema. Note that the mentioned expect a schema in XML format.
    <p>
        <div>
            <ul>
                <li><a href='#SchemaDefinition-Endpoints'>Endpoint Overview</a></li>
                <li><a href='#SchemaDefinition-Structure'>Schema Structure</a></li>
            </ul>
        </div>
<h2 id="SchemaDefinition-Endpoints">Endpoint Overview <a href="#top">&uarr;</a></h2>
<p>&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/admin-api">Try it out - API Component "Admin"</a><br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
        <div>
            <ul>
                <li><a href='#SchemaDefinition-RetrievingtheSchema'>Retrieve your Schema</a></li>
                <li><a href='#SchemaDefinition-ValidateSchema'>Validate your Schema</a></li>
                <li><a href='#SchemaDefinition-UpdateSchema'>Update your Schema</a></li>
            </ul>
        </div>
        <h3 id="SchemaDefinition-RetrievingtheSchema">Retrieve your Schema <a href="#top">&uarr;</a></h3>
        <p>You can retrieve your schema by sending a GET request to the URL <code>/admin/schema</code> (<a href="https://developer.yuuvis.com/Apis/Endpoints/admin-api">"Get the raw tenant schema"</a> endpoint). This schema contains your tenant-specific, user-defined object types, properties, and so on. It does not contain any system types, meaning you can upload it as it is without the system behaving differently afterwards. Only the version number of the schema and the modification date would change. Underneath the tenant-specific schema lies a preconfigured global schema which can not be be altered. To retrieve a complete schema consisting of the global schema and the additions specific to the tenant of the user that requests it, use <code>/schema/native</code> (<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">"Get the applied tenant schema"</a> endpoint).</p>
        <div style="border-width: 1px;">
            <div style="border-bottom-width: 1px;">
                <b>Retrieving the Schema</b></div>
            <div>
                <pre>Request getSchemaRequest = new Request.Builder()
		.header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
		.url(baseUrl + &quot;/admin/schema&quot;)
		.get()
		.build();</pre>
            </div>
        </div>
        <p>The OkHttpClient instance makes it easy to write the schema to a file.</p>
        <div style="border-width: 1px;">
            <div style="border-bottom-width: 1px;"><b>Write the Schema to a File</b></div>
            <div>
                <pre>try(FileOutputStream fos = new FileOutputStream(&quot;activeSchema.xml&quot;)) {
    Response activeSchemaResponse = client.newCall(getSchemaRequest).execute();
    byte[] bytes = activeSchemaResponse.body().bytes();
    fos.write(bytes);
}</pre>
            </div>
        </div>
<p><b>Responses</b></p>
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
<td>403</td>
<td>Forbidden</td>
</tr>
</table>
        <h3 id="SchemaDefinition-ValidateSchema">Validate your Schema <a href="#top">&uarr;</a></h3>
        <p>You use a POST request for the URL <code>/admin/schema/validate</code> to verify that your modified schema is valid (<a href="https://developer.yuuvis.com/Apis/Endpoints/admin-api">"Validate a schema"</a> endpoint). This requires an XML schema; in the example, under the path <code>./schemaToValidate.xml</code>. The schema is sent as a multipart in the body of the request.</p>
        <div style="border-width: 1px;">
            <div style="border-bottom-width: 1px;"><b>Validating a Schema</b></div>
            <div class="codeContent panelContent pdl">
                <pre>String filename = &quot;./schemaToValidate.xml&quot;;
RequestBody requestBody = new MultipartBody.Builder()
        .setType(MultipartBody.FORM)
        .addFormDataPart(&quot;file&quot;, &quot;schema.xml&quot;, RequestBody.create(MediaType.parse(&quot;application/xml; charset=utf-8&quot;), new File(filename)))
        .build();
Request validateSchemaRequest = new Request.Builder()
	.header(&quot;Ocp-Apim-Subscription-Key&quot;, key)
        .url(baseUrl + &quot;/admin/schema/validate&quot;)
        .post(requestBody)
        .build();</pre>
            </div>
        </div>
        <p>The response to this request contains an HTTP status code and the validation result in JSON format. You can simply output this to the console after the request was called using an OkHttpClient instance.</p>
        <div style="border-width: 1px;">
            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;">
                <b>Console Output of the Validation Result</b>
            </div>
            <div>
                <pre>Response validationResponse = client.newCall(validateSchemaRequest).execute();
System.out.println(validationResponse.code());
String validationResponseAsString = validationResponse.body().string();
System.out.println(validationResponseAsString);</pre>
            </div>
        </div>
        <p>In the case of a valid schema, the response contains the HTTP status code 200 and the validation result is an empty list, meaning it does not contain any validation errors.</p>
        <div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Result of a Successful Validation </b></div>
            <div class="codeContent panelContent pdl">
                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence">{
    &quot;validationErrors&quot;: []
}</pre>
            </div>
        </div>
        <p>If, however, the schema is not valid, the response contains the HTTP status code 422 and there is at least one validation error.</p>
        <div class="code panel pdl conf-macro output-block" data-hasbody="true" data-macro-name="code" style="border-width: 1px;">
            <div class="codeHeader panelHeader pdl" style="border-bottom-width: 1px;"><b>Result of an Unsuccessful Validation </b></div>
            <div class="codeContent panelContent pdl">
                <pre class="syntaxhighlighter-pre" data-syntaxhighlighter-params="brush: java; gutter: true; theme: Confluence" data-theme="Confluence">{
    &quot;validationErrors&quot;: [{
        &quot;message&quot;: &quot;Invalid property reference 'name' in type definition 'email'.&quot;
    }]
}</pre>
            </div>
        </div>
        <h3 id="SchemaDefinition-UpdateSchema">Update your Schema <a href="#top">&uarr;</a></h3>
        <p>To bring in your schema modifications update your tenant-specific schema using the <a href="https://developer.yuuvis.com/Apis/Endpoints/admin-api">"Update the tenant schema"</a> endpoint. This endpoint validates your new schema first, before it will completely overwrite the existing one.</p>
<p><b>Responses</b></p>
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
<td>422</td>
<td>Schema contains Errors</td>
</tr>
</table>
                <h2 id="SchemaDefinition-Structure">Schema Structure <a href="#top">&uarr;</a></h2>
                <div>
                    <ul>
                        <li><a href='#SchemaDefinition-Type-Ids'>Type-Ids</a></li>
                        <li><a href='#SchemaDefinition-PropertyDefinitions'>Property Definitions</a>
                            <ul>
                                <li><a href='#SchemaDefinition-IntegerPropertyDefinitions'>Integer Property Definitions</a></li>
                                <li><a href='#SchemaDefinition-DateTimePropertyDefinitions'>DateTime Property Definitions</a></li>
                                <li><a href='#SchemaDefinition-DecimalPropertyDefinitions'>Decimal Property Definitions</a></li>
                                <li><a href='#SchemaDefinition-StringPropertyDefinitions'>String Property Definitions</a></li>
                                <li><a href='#SchemaDefinition-TablePropertyDefinitions'>Table Property Definitions</a></li>
                           </ul>
                        </li>
                        <li><a href='#SchemaDefinition-ObjectTypeDefinitions'>Object Type Definitions</a>
                            <ul>
                                <li><a href='#SchemaDefinition-DocumentObjectTypeDefinitions'>Document Object Type Definitions</a></li>
                                <li><a href='#SchemaDefinition-FolderObjectTypeDefinitions'>Folder Object Type Definitions</a></li>
                                <li><a href='#SchemaDefinition-SecondaryObjectTypeDefinitions'>Secondary Object Type Definitions</a></li>
                            </ul>
                        </li>
                        <li><a href='#SchemaDefinition-SystemProperties'>System Properties</a></li>
                    </ul>
                </div>
                <p>An object must have one and only one object type. The object type classifies the object and defines the properties that the object must have or is allowed to have (properties may be optional). The schema defines a set of object types and a set of properties. There are furthermore some metadata like 'version' or 'lastModificationDate ', whose values are provided by the system.</p>
                <div style="border-width: 1px;">
                    <div style="border-bottom-width: 1px;">
                        <b>A valid example schema</b>
                    </div>
                    <div>
                        <pre>&lt;schema xmlns="http://optimal-systems.org/ns/dmscloud/schema/v5.0/" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://optimal-systems.org/ns/dmscloud/schema/v5.0/ dmsCloud-schema.xsd"&gt;
        &lt;propertyStringDefinition&gt;
            &lt;id&gt;from&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyStringDefinition&gt;
        &lt;propertyStringDefinition&gt;
            &lt;id&gt;to&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;multi&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyStringDefinition&gt;
	&lt;propertyStringDefinition&gt;
            &lt;id&gt;subject&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
            &lt;defaultValue&gt;hello&lt;/defaultValue&gt;
            &lt;maxLength&gt;20&lt;/maxLength&gt;
	    &lt;minLength&gt;4&lt;/minLength&gt;
	&lt;/propertyStringDefinition&gt;
	&lt;propertyDateTimeDefinition&gt;
            &lt;id&gt;received&lt;/id&gt;
            &lt;propertyType&gt;datetime&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyDateTimeDefinition&gt;
	&lt;typeDocumentDefinition&gt;
            &lt;id&gt;email&lt;/id&gt;
            &lt;baseId&gt;system:document&lt;/baseId&gt;
            &lt;propertyReference&gt;from&lt;/propertyReference&gt;
            &lt;propertyReference&gt;to&lt;/propertyReference&gt;
            &lt;propertyReference&gt;received&lt;/propertyReference&gt;
	    &lt;contentStreamAllowed&gt;required&lt;/contentStreamAllowed&gt;
        &lt;/typeDocumentDefinition&gt;
&lt;/schema&gt;</pre>
                    </div>
                </div>
                <p>By default the maximum number of property definitions in a tenant-specific schema is 20. A system integrator can change this limit via the parameter <code>schema.tenant.properties.limit</code> in the system service. If you want to increase this limit it is recommended to increase the maximum number of fields in your elasticsearch index as well.
                    <br/>
                </p>
                <h3 id="SchemaDefinition-Type-Ids">Type-Ids <a href="#top">&uarr;</a></h3>
                <p>In every property definition and every object type definition the attribute <em>id</em> is required. It is used to identify the object type or property. An id is a string of at most 63 characters and must match the regular expression<b>([a-zA-Z][a-zA-Z0-9]*:)?[a-zA-Z][a-zA-Z0-9]*</b>.</p>
                <p>Type-ids are also used as the name of the type, e.g. in query operations. Hence, it is recommended to choose meaningful values for type-ids.</p>
                <p>The part before the ':' is the prefix. In tenant-specific types the prefix is always &quot;ten&quot;+&lt;tenant name&gt;. Almost always you can omit the prefix when designing a schema or importing objects or creating search queries. The prefix is added automatically.</p>
                <h3 id="SchemaDefinition-PropertyDefinitions">Property Definitions <a href="#top">&uarr;</a></h3>
                <p>All property definitions have the following attributes.</p>
                <div>
                    <table border="1" cellspacing="50" cellpadding="50">
                        <tbody>
                            <tr>
                                <th>Attribute</th>
                                <th>Type</th>
                                <th>Required</th>
                                <th>Description</th>
                            </tr>
                            <tr>
                                <td>id</td>
                                <td>String</td>
                                <td align="center">yes</td>
                                <td>The type-id of the property. It uniquely identifies the property in the schema.</td>
                            </tr>
                            <tr>
                                <td>localNamespace</td>
                                <td>URI</td>
                                <td align="center">no</td>
                                <td>By using namespaces, it is possible to form groups of properties and object types.</td>
                            </tr>
                            <tr>
                                <td>description</td>
                                <td>String</td>
                                <td align="center">no</td>
                                <td>Describes the property.</td>
                            </tr>
                            <tr>
                                <td>propertyType</td>
                                <td>Enum</td>
                                <td align="center">yes</td>
                                <td>This indicates the type of this property. The following types are supported:
                                    <br/>
                                    <ul>
                                        <li><code>boolean<br/></code></li>
                                        <li><code>integer<br/></code></li>
                                        <li><code>datetime<br/></code></li>
                                        <li><code>decimal<br/></code></li>
                                        <li><code>string<br/></code></li>
                                        <li><code>table<br/></code></li>
                                        <li><code>id</code></li>
                                    </ul>
                                </td>
                            </tr>
                            <tr>
                                <td>cardinality</td>
                                <td>Enum</td>
                                <td align="center">yes</td>
                                <td>
                                    <p>Defines whether the property can have at most one or an arbitrary number of values. Possible values are <em>single</em> and <em>multi</em>.</p>
                                </td>
                            </tr>
                            <tr>
                                <td>required</td>
                                <td>Boolean</td>
                                <td align="center">yes</td>
                                <td>If true, then there must be at least one value of this property in the object. If a property is required and has no default value the application must provide a value during a create operation.</td>
                            </tr>
                            <tr>
                                <td>queryable</td>
                                <td>Boolean</td>
                                <td align="center">no</td>
                                <td>Indicates whether or not the property may appear in the WHERE clause of a query statement. Default is <em>true</em>. Only for table properties is <em>false</em> allowed.</td>
                            </tr>
                            <tr>
                                <td>defaultValue</td>
                                <td>depending on the
                                    <br/>propertyType</td>
                                <td align="center">no</td>
                                <td>
                                    <p>The value that the system sets for the property if no value is provided when the object is created. If the cardinality is <em>multi</em> there can be more than one default value and a list of all default values is provided.</p>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p>Depending on the property-type a property can have specific attributes.</p>
                <h4 id="SchemaDefinition-IntegerPropertyDefinitions">Integer Property Definitions</h4>
                <div>
                    <table border="1" cellspacing="50" cellpadding="50">
                        <tbody>
                            <tr>
                                <th>Attribute</th>
                                <th>Type</th>
                                <th>Required</th>
                                <th>Description</th>
                            </tr>
                            <tr>
                                <td>maxValue</td>
                                <td>Integer</td>
                                <td>no</td>
                                <td>The maximum value allowed for this property</td>
                            </tr>
                            <tr>
                                <td>minValue</td>
                                <td>Integer</td>
                                <td>no</td>
                                <td>The minimum value allowed for this property.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <h4 id="SchemaDefinition-DateTimePropertyDefinitions">DateTime Property Definitions</h4>
                <div>
                    <table border="1" cellspacing="50" cellpadding="50">
                        <tbody>
                            <tr>
                                <th>Attribute</th>
                                <th>Type</th>
                                <th>Required</th>
                                <th>Description</th>
                            </tr>
                            <tr>
                                <td>resolution</td>
                                <td>Enum</td>
                                <td>no</td>
                                <td>The sole supported value is date. If the resolution is set to date the property can only store values without time portion and these values meet the format yyy-MM-dd.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
       <h4 id="SchemaDefinition-DecimalPropertyDefinitions">Decimal Property Definitions</h4>
                <p>Decimal properties support values of 64-bit precision (IEEE 754).
                    <br/>
                </p>
                <div>
                    <table border="1" cellspacing="50" cellpadding="50">
                        <tbody>
                            <tr>
                                <th>Attribute</th>
                                <th>Type</th>
                                <th>Required</th>
                                <th>Description</th>
                            </tr>
                            <tr>
                                <td>maxValue</td>
                                <td>Decimal</td>
                                <td>no</td>
                                <td>The maximum value allowed for this property</td>
                            </tr>
                            <tr>
                                <td>minValue</td>
                                <td>Decimal</td>
                                <td>no</td>
                                <td> The minimum value allowed for this property. </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <h4 id="SchemaDefinition-StringPropertyDefinitions">String Property Definitions</h4>
                <div>
                    <table border="1" cellspacing="50" cellpadding="50">
                        <tbody>
                            <tr>
                                <th>Attribute</th>
                                <th>Type</th>
                                <th>Required</th>
                                <th>Description</th>
                            </tr>
                            <tr>
                                <td>maxLength</td>
                                <td>Integer</td>
                                <td>no</td>
                                <td>The maximum length (in characters) allowed for a value of this property.</td>
                            </tr>
                            <tr>
                                <td>minLength</td>
                                <td>Integer</td>
                                <td>no</td>
                                <td>The minimum length (in characters) allowed for a value of this property.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <h4 id="SchemaDefinition-TablePropertyDefinitions">Table Property Definitions</h4>
                <p>The column types of a table property are defined by a list of property definitions inside the table property definition. Each column property definition has its own attributes, such as <em>required</em> or <em>default value</em>. The values are applied to each row entry. The <em>cardinality</em> of a column property definition must be <em>single</em>.</p>
                <p>Table properties differ depending on the value of the property <em>queryable</em>. If queryable is <em>false</em>, the table must not appear in &quot;where&quot; clauses in search queries. However, you can still find objects using full-text conditions on values stored in the table (query keyword 'CONTAINS'). If <em>queryable</em> is <em>true</em>, you can apply more precise search queries to the table, but you will need more disk space to store objects.</p><pre>The number of rows and columns of a table property definition is limited to a maximum of 512 columns and 1024 rows.</pre>
                <div style="border-width: 1px;">
                    <div style="border-bottom-width: 1px;">
                        <b>An example schema with a table property</b>
                    </div>
                    <div>
                        <pre>
&lt;schema xmlns="http://optimal-systems.org/ns/dmscloud/schema/v5.0/" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://optimal-systems.org/ns/dmscloud/schema/v5.0/ dmsCloud-schema.xsd"&gt;
        &lt;propertyTableDefinition&gt;
            &lt;id&gt;aTableProperty&lt;/id&gt;
            &lt;propertyType&gt;table&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;false&lt;/required&gt;
            &lt;propertyStringDefinition&gt;
                &lt;id&gt;col0&lt;/id&gt;
                &lt;propertyType&gt;string&lt;/propertyType&gt;
                &lt;cardinality&gt;single&lt;/cardinality&gt;
                &lt;required&gt;false&lt;/required&gt;
            &lt;/propertyStringDefinition&gt;
            &lt;propertyIntegerDefinition&gt;
                &lt;id&gt;col1&lt;/id&gt;
                &lt;propertyType&gt;integer&lt;/propertyType&gt;
                &lt;cardinality&gt;single&lt;/cardinality&gt;
                &lt;required&gt;false&lt;/required&gt;
            &lt;/propertyIntegerDefinition&gt;
            &lt;propertyDateTimeDefinition&gt;
                &lt;id&gt;col2&lt;/id&gt;
                &lt;propertyType&gt;datetime&lt;/propertyType&gt;
                &lt;cardinality&gt;single&lt;/cardinality&gt;
                &lt;required&gt;false&lt;/required&gt;
            &lt;/propertyDateTimeDefinition&gt;
            &lt;propertyDecimalDefinition&gt;
                &lt;id&gt;col3&lt;/id&gt;
                &lt;propertyType&gt;decimal&lt;/propertyType&gt;
                &lt;cardinality&gt;single&lt;/cardinality&gt;
                &lt;required&gt;false&lt;/required&gt;
            &lt;/propertyDecimalDefinition&gt;
    &lt;/propertyTableDefinition&gt;
&lt;/schema&gt;
</pre>
                    </div>
                </div>
                <h3 id="SchemaDefinition-ObjectTypeDefinitions">Object Type Definitions <a href="#top">&uarr;</a></h3>
                <p>There are different groups of object type definitions.</p>
                <ul>
                    <li> document object types</li>
                    <li> folder object types</li>
                    <li> secondary object types</li>
                </ul>
                <p>In a schema all object type definitions must appear in this order. First all document object type definitions, than all folder object type definitions and so on.</p>
                <p>All object type definitions have the following attributes.</p>
                <div>
                    <table border="1" cellspacing="50" cellpadding="50">
                        <tbody>
                            <tr>
                                <th>Attribute</th>
                                <th>Type</th>
                                <th>Required</th>
                                <th>Description</th>
                            </tr>
                            <tr>
                                <td>id</td>
                                <td>String</td>
                                <td>yes</td>
                                <td>
                                    <p>The type id of the object type. It uniquely identifies the object type in the schema.</p>
                                </td>
                            </tr>
                            <tr>
                                <td>localNamespace</td>
                                <td>URI</td>
                                <td>no</td>
                                <td>By using namespaces, it is possible to form groups of properties and object types.</td>
                            </tr>
                            <tr>
                                <td>description</td>
                                <td>String</td>
                                <td>no</td>
                                <td>Describes the property-type.</td>
                            </tr>
                            <tr>
                                <td>baseId</td>
                                <td>Enum</td>
                                <td>yes</td>
                                <td>
                                    <p>This indicates the base type of this object type. The following object types are supported: </p>
                                    <ul>
                                        <li><code>system:document</code></li>
                                        <li><code>system:folder</code>
                                            <br/>
                                        </li>
                                        <li><code>system:secondary</code>
                                            <br/>
                                        </li>
                                    </ul>
                                </td>
                            </tr>
                            <tr>
                                <td>PropertyReference</td>
                                <td>String</td>
                                <td>no</td>
                                <td>
                                    <p>Reference by id to a property. An object type can have an arbitrary number of property references.</p>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p>A tenant-specific object type can have references to both tenant-specific and global properties.</p>
                <h4 id="SchemaDefinition-DocumentObjectTypeDefinitions">Document Object Type Definitions</h4>
                <p>Document object types are the elementary object types. To store objects with content, the object's type must be a document type.
                    <br/>
                </p>
                <p>Document object type definitions have the following specific attributes.</p>
                <p>
                    <br/>
                </p>
                <div>
                    <table border="1" cellspacing="50" cellpadding="50">
                        <tbody>
                            <tr>
                                <th>Attribut</th>
                                <th>Type</th>
                                <th>Required</th>
                                <th>Description</th>
                            </tr>
                            <tr>
                                <td>contentStreamAllowed</td>
                                <td>Enum</td>
                                <td>yes</td>
                                <td>
                                    <p>This indicates whether objects of this type must, must not, or may have content.</p>
                                    <p>Possible values are:</p>
                                    <ul>
                                        <li><code>required<br/></code></li>
                                        <li><code>notallowed</code><code><br/></code></li>
                                        <li><code>allowed</code><em> (default)
                            <br/>
                            </em>
                                        </li>
                                    </ul>
                                </td>
                            </tr>
                            <tr>
                                <td>seconaryObjectTypeId</td>
                                <td>String</td>
                                <td>no</td>
                                <td>
                                    <p>References to secondary object types (if there are several secondary object types, they are listed one below the other). Determines which secondary object types an instance of this object type receives when it is created.</p>
                                    <p>In contrast to the CMIS specification, in which the secondary object types can be determined freely on each object instance, the schema specifies which secondary object types an object instance must have.</p>
                                </td>
                            </tr>
                            <tr>
                                <td><code>fileable</code></td>
                                <td>Boolean</td>
                                <td>no</td>
                                <td>Indicates whether objects of this type can have a parent object. Parent objects must be folders and are referenced in the document by the <code>parentId</code> property.</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p>
                    <br/>
                </p>
                <h4 id="SchemaDefinition-FolderObjectTypeDefinitions">Folder Object Type Definitions</h4>
                <p>Folder objects cannot have content. Fileable objects can be assigned to a folder object. Then the folder object is the parent of the fileable objects and the fileable objects are the children of the folder object. The properties of a folder can be marked to be <em>queryableOnChildren</em>. That means, you can use these properties in search queries on child objects. For more details take a look at the search documentation. The attribute <em>queryableOnChildren</em> is an attribute of property references, not of properties. If different folder types reference the same property, <em>queryableOnChildren</em> can have different values in each property reference. The default value of <em>queryableOnChildren</em> is <em>false</em>.</p>
                <div style="border-width: 1px;">
                    <div style="border-bottom-width: 1px;">
                        <b>A schema containing folder object types</b>
                    </div>
                    <div>
                        <pre>&lt;schema xmlns="http://optimal-systems.org/ns/dmscloud/schema/v5.0/" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://optimal-systems.org/ns/dmscloud/schema/v5.0/ dmsCloud-schema.xsd"&gt;
        &lt;propertyStringDefinition&gt;
            &lt;id&gt;str1&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyStringDefinition&gt;
        &lt;propertyStringDefinition&gt;
            &lt;id&gt;str2&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyStringDefinition&gt;
	&lt;propertyStringDefinition&gt; 
		&lt;id&gt;str3&lt;/id&gt; 
		&lt;propertyType&gt;string&lt;/propertyType&gt;
		&lt;cardinality&gt;single&lt;/cardinality&gt;
		&lt;required&gt;true&lt;/required&gt;
	&lt;/propertyStringDefinition&gt;
        &lt;typeDocumentDefinition&gt;
            &lt;id&gt;documentType1&lt;/id&gt;
            &lt;baseId&gt;system:document&lt;/baseId&gt;
            &lt;propertyReference&gt;str1&lt;/propertyReference&gt;
            &lt;contentStreamAllowed&gt;required&lt;/contentStreamAllowed&gt;
	    &lt;fileable&gt;true&lt;/fileable&gt;
        &lt;/typeDocumentDefinition&gt;
    	&lt;typeFolderDefinition&gt;
    	    &lt;id&gt;folderA&lt;/id&gt;
            &lt;baseId&gt;system:folder&lt;/baseId&gt;
       	    &lt;propertyReference&gt;str1&lt;/propertyReference&gt;
            &lt;propertyReference queryableOnChildren="true"&gt;str2&lt;/propertyReference&gt;
    	&lt;/typeFolderDefinition&gt;
    	&lt;typeFolderDefinition&gt;
            &lt;id&gt;folderB&lt;/id&gt;
            &lt;baseId&gt;system:folder&lt;/baseId&gt;
            &lt;propertyReference queryableOnChildren="true"&gt;str1&lt;/propertyReference&gt;
            &lt;propertyReference queryableOnChildren="false"&gt;str2&lt;/propertyReference&gt;
            &lt;propertyReference queryableOnChildren="true"&gt;str3&lt;/propertyReference&gt;
    	&lt;/typeFolderDefinition&gt;
&lt;/schema&gt;</pre>
                    </div>
                </div>
                <h4 id="SchemaDefinition-SecondaryObjectTypeDefinitions">Secondary Object Type Definitions</h4>
                <p>Secondary object types are abstract. This means that secondary object types cannot be instantiated. Secondary object types allow you to design a more complex schema. In a way the concept of secondary object types is similar to the concept of inheritance.</p>
                <p>Secondary object types can be used to group properties and then assign these property groups to other object types. Like other object types, a secondary object type can have references to properties. Document object types can in turn reference secondary object types, which gives them their properties.</p>
                <p>Document object types have a property <em>system:secondaryObjectTypeIds</em> that contains the secondary object types associated with the document object type in the schema. This allows secondary object types to be taken into account during the search. The property <em>system:secondaryObjectTypeIds</em> is set by the repository using the schema.</p>
                <p>Secondary object types can also be without properties. Their use can then be understood as categorization of document types (tagging).</p>
                <div style="border-width: 1px;">
                    <div style="border-bottom-width: 1px;">
                        <b>A schema containing secondary object types</b>
                    </div>
                    <div>
                        <pre>&lt;schema xmlns="http://optimal-systems.org/ns/dmscloud/schema/v5.0/" 
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
        xsi:schemaLocation="http://optimal-systems.org/ns/dmscloud/schema/v5.0/ dmsCloud-schema.xsd"&gt;
        &lt;propertyStringDefinition&gt;
            &lt;id&gt;str1&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyStringDefinition&gt;
        &lt;propertyStringDefinition&gt;
            &lt;id&gt;str2&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyStringDefinition&gt;
        &lt;propertyStringDefinition&gt;
            &lt;id&gt;str3&lt;/id&gt;
            &lt;propertyType&gt;string&lt;/propertyType&gt;
            &lt;cardinality&gt;single&lt;/cardinality&gt;
            &lt;required&gt;true&lt;/required&gt;
        &lt;/propertyStringDefinition&gt;
        &lt;typeDocumentDefinition&gt;
            &lt;id&gt;documentType1&lt;/id&gt;
            &lt;baseId&gt;system:document&lt;/baseId&gt;
            &lt;propertyReference&gt;str1&lt;/propertyReference&gt;
            &lt;contentStreamAllowed&gt;required&lt;/contentStreamAllowed&gt;
            &lt;secondaryObjectTypeId&gt;secondaryA&lt;/secondaryObjectTypeId&gt;
        &lt;/typeDocumentDefinition&gt;
        &lt;typeSecondaryDefinition&gt;
            &lt;id&gt;secondaryA&lt;/id&gt;
            &lt;baseId&gt;system:secondary&lt;/baseId&gt;
            &lt;propertyReference&gt;str2&lt;/propertyReference&gt;
        &lt;/typeSecondaryDefinition&gt;
        &lt;typeSecondaryDefinition&gt;
            &lt;id&gt;secondaryB&lt;/id&gt;
            &lt;baseId&gt;system:secondary&lt;/baseId&gt;
            &lt;propertyReference&gt;str2&lt;/propertyReference&gt;
            &lt;propertyReference&gt;str3&lt;/propertyReference&gt;
        &lt;/typeSecondaryDefinition&gt;
&lt;/schema&gt;</pre>
                    </div>
                </div>
                <p>Consider the example schema. If a document of type <em>documentType1</em> is created, it may have values for the properties <em>str1</em> and <em>str2</em>. For <em>str1</em> this is obvious, because there is a reference to <em>str1</em> in the definition of <em>documentType1.</em> For <em>str2</em> there is no direct reference, but the definition of <em>documentType1</em> has a reference to the secondary object type <em>secondaryA</em> and <em>secondaryA</em> has a reference to <em>str2</em>.</p>
                <p>Furthermore, properties induced by secondary object types are treated like &quot;normal&quot; properties in a document. The attributes of a property are respected. For example, a document of type <em>documentType1</em> not only may have a value for <em>str2</em>, it must have a value, because <em>str2</em> is a required property. It makes no difference, if a document type references the property types directly or indirectly via a secondary object type.</p>
                <p>In the metadata of a document you can not see anymore, if a property is referenced directly or indirectly in the schema. All properties are plain in the <em>properties</em>-list. For example, the metadata of a document of <em>documentType1</em> may look like this:</p>
                <div style="border-width: 1px;">
                    <div style="border-bottom-width: 1px;">
                        <b>Metadata of a document of type documentType1</b>
                    </div>
                    <div>
                        <pre>{
    "objects": [
        {
            "properties": {
                "system:objectId": {
                    "value": "7bce6618-2b0e-4abf-af26-e4137e6b0461"
                },
                "system:baseTypeId": {
                    "value": "system:document"
                },
                "system:objectTypeId": {
                    "value": "documentType1"
                },
                "system:secondaryObjectTypeIds": {
                    "value": [
                        "secondaryA"
                    ]
                },
                &lt;...&gt;
                "str1": {
                    "value": "abc"
                },
                "str2": {
                    "value": "def"
                }
            },
            "contentStreams": [
                &lt;...&gt;
            ]
        }
    ]
}</pre>
                    </div>
                </div>
                <h3 id="SchemaDefinition-SystemProperties">System Properties <a href="#top">&uarr;</a></h3>
                <p>In addition to the properties assigned to the object types in the schema, each object type has a set of system properties (e.g. <em>system:objectId</em>, <em>system:createdBy</em>, <em>system:creationDate</em>). The values of system properties are set by the system.</p>