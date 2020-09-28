<h1>Release</h1>
<p>In general, we deliver new features in frequent intervals. </p> 
<h2 id="April_30_2020">New Endpoint (as of 30th April 2020)</h2>
<h3>Additional PATCH endpoint for lean updates of metadata</h3>
<p>Using the new <a href='https://developer.yuuvis.com/Apis/Endpoints/dms-core-api'>"PATCH update document metadata by ID"</a> endpoint, you can update values of selected properties of an object's metadata, leaving the values of the other properties unchanged.
</p>
<p>This allows for very lean updates in case you just want to set a certain property of an object to some value, since any (non-system) property not submitted is left unchanged. In contrast, the <a href='https://developer.yuuvis.com/Apis/Endpoints/dms-core-api'>"POST update document metadata by ID"</a> requires a complete set of properties, thus typically requiring a <a href='https://developer.yuuvis.com/Apis/Endpoints/dms-core-api'>"GET document metadata by ID"</a> beforehand.
</p>
<p>&rarr; <a href="./Update-documents#UpdatingDocumentsviaCoreAPI-UpdateMetadata">How to Update Documents</a></p>
<h2 id="Oct_2020"> New Endpoint (as of October 2020)</h2>
<h3>Administration GET endpoint for system metrics</h3>
<p>Using the new <a href='https://developer.yuuvis.com/Apis/Endpoints/admin-api'>"GET metrics from your system"</a> endpoint, you get information about how many documents (objects) are currently stored in your tenant in total including their total size. This data enables you to run quantitative assessments and, e.g., compare or track performance or production.</p>