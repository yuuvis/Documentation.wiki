<h1>Breaking Changes</h1>
<p>In general, we try to deploy API changes in a non-breaking way. If this is not possible, you'll find all necessary and vital information on this page. The following <b>breaking changes</b> are incompatible changes we had to deploy into operation, and therefore you - as a user of our API - need to be aware of them and take action accordingly.</p> 
<h2>Version 2.0 (as of 13th December 2019)</h2>
<h3>Renaming of system properties from "enaio" to "system"</h3>
<p>The API comes with a personal, tenant-specific schema, which consists of unchangeable system properties, and the global schema. It determines the attributes and properties that objects must or may have. Our system properties have been renamed from "enaio" to "system".</p>
<p><b>Example:</b> System properties <i>enaio:objectId, enaio:createdBy and enaio:creationDate</i> have been renamed to <i>system:objectId, system:createdBy and system:creationDate</i>.</p>
<p><b>Action:</b> Please update all used system properties accordingly in your sources.</p>
<p>&rarr; <a href="./Schema-definition">Schema Definition</a></p>

<h3>Schema version has been updated to 5.0</h3>
Your personal, tenant-specific schema, consists of unchangeable system properties, and the global schema. It determines the attributes and properties that objects must or may have. You can retrieve your schema by sending a GET request to the URL /admin/schema ("Get the raw tenant schema" endpoint) and bring in your schema modifications update using POST request to the URL /admin/schema ("Update the tenant schema" endpoint). Note that the schema's version has been modified from 4.0 to 5.0.
<pre>&lt;schema xmlns="http://optimal-systems.org/ns/dmscloud/schema/<b>v5.0</b>/" ...</pre>
<p><b>Action:</b> If you are going to update a schema make sure, that you use the new version number 5.0.</p>
<p>&rarr; <a href="./Schema-definition">Schema Definition</a></p>