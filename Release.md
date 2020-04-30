<h1>Release</h1>
<p>In general, we deliver new features in frequent intervals. </p> 
<h2>We offer a new PATCH endpoint for lean updates of metadata. (as of 30th April 2020)</h2>
<h3>Additional endpoint for updating</h3>
<p>Once you worked a bit with yuuvis<sup>®</sup> Ultimate, you know you can update metadata by using the endpoint POST /objects/{objectId}, where you provide a full set of the metadata for the update. This is the way to go if you aquire the complete metadata beforehands – via GET /objects/{objectId} – modify some of it, and then resubmit the complete set.
Using the new endpoint we offer – PATCH /objects/{objectId} – you to only provide the properties of your metadata you want to be updated for a given object, which allows you to be agnostic the current values of all other properties of the metadata set, thus skipping the need to aquire these beforehands via a GET request, saving you the data roundtrip.
</p>

<p>&rarr; <a href="./Update-documents#UpdatingDocumentsviaCoreAPI-UpdateMetadata">How to Update Documents</a></p>