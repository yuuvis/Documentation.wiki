<h1 id="SchemaDefinition-Endpoints">Endpoint Overview - Configuration and Settings</h1>
        <div>
            <ul>
                <li><a href='#SchemaDefinition-RetrieveSchema'>Retrieve your Schema</a></li>
                <li><a href='#SchemaDefinition-ValidateSchema'>Validate your Schema</a></li>
                <li><a href='#SchemaDefinition-UpdateSchema'>Update your Schema</a></li>
            </ul>
        </div>
        <h2 id="SchemaDefinition-RetrievingtheSchema">Retrieve your Schema</h2>
        <p>You can retrieve your schema by sending a GET request to the URL <code>/admin/schema</code> (<a href="https://yuuvis.io/docs/services/yuuvis-admin/operations/get-admin-schema?" target="_blank">"Get the raw tenant schema"</a> endpoint). This schema contains your tenant-specific, user-defined object types, properties, and so on. It does not contain any system types, meaning you can upload it as it is without the system behaving differently afterwards. Only the version number of the schema and the modification date would change. Underneath the tenant-specific schema lies a preconfigured global schema which can not be be altered. To retrieve a complete schema consisting of the global schema and the additions specific to the tenant of the user that requests it, use <code>/dms/schema</code> (<a href="https://yuuvis.io/docs/services/yuuvis-dms-core/operations/get-dms-schema-native?" target="_blank">"Get the applied tenant schema"</a> endpoint).</p>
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
        <h2 id="SchemaDefinition-ValidateSchema">Validate your Schema</h2>
        <p>You use a POST request for the URL <code>/admin/schema/validate</code> to verify that your modified schema is valid (<a href="https://yuuvis.io/docs/services/yuuvis-admin/operations/post-admin-schema-validate?" target="_blank">"Validate a schema"</a> endpoint). This requires an XML schema; in the example, under the path <code>./schemaToValidate.xml</code>. The schema is sent as a multipart in the body of the request.</p>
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
        <h2 id="SchemaDefinition-UpdateSchema">Update your Schema</h2>
        <p>To bring in your schema modifications update your tenant-specific schema using the <a href="https://yuuvis.io/docs/services/yuuvis-admin/operations/post-admin-schema?" target="_blank">"Update the tenant schema"</a> endpoint. This endpoint validates your new schema first, before it will completely overwrite the existing one.<p>
                <hr>