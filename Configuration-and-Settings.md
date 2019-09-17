<hr>
<h1 id="SchemaDefinition-Endpoints">Endpoint Overview</h1>
        <div>
            <ul>
                <li><a href='#SchemaDefinition-RetrieveSchema'>Retrieve your Schema (GET)</a><br>
The <b>"Get the raw tenant schema"</b> endpoint returns the raw schema of the tenant (XML) belonging to you as the logged on user.</li>
                <li><a href='#SchemaDefinition-ValidateSchema'>Validate your Schema (POST)</a><br>
The <b>"Validate a schema"</b> endpoint validates a schema and returns a list of validation error messages, if any.</li>
                <li><a href='#SchemaDefinition-UpdateSchema'>Update your Schema (POST)</a><br>
The <b>"Update the tenant schema"</b> endpoint validates your schema first, before it will completely overwrite the existing one. If the schema is not valid, no update takes place.</li>
            </ul>
        </div>
<hr>
&rarr; see also "<a href="https://github.com/yuuvis/Documentation/wiki/Schema-definition" target="_blank">Schema Definition</a>"