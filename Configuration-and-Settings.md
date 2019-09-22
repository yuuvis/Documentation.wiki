<h1 id="SchemaDefinition-Endpoints">Endpoint Overview</h1>
<table>
            <tr>
              <th>method | endpoint</th>
              <th>description</th>
            </tr>
            <tr>
              <td>GET | Retrieve your Schema</td>
              <td>... returns the raw schema of the tenant (XML) belonging to you as the logged on user</td>
            </tr>
            <tr>
              <td>POST | Validate your Schema</td>
              <td>... validates a schema and returns a list of validation error messages, if any</td>
            </tr>
            <tr>
              <td>POST | Update your Schema</td>
              <td>... validates your schema first, before it will completely overwrite the existing one. If the schema is not valid, no update takes place</td>
            </tr>
</table>
&rarr; Read about "<a href="https://github.com/yuuvis/Documentation/wiki/Schema-definition" target="_blank">Schema Definition</a>"<br>
&rarr; "<a href="https://yuuvis.io/apis/endpoints/yuuvis-admin" target="_blank">Try it out ...</a>"<hr>