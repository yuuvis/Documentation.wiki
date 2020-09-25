<h1 id="Admin">Schema administration and system metrics endpoints</h1>
<p>&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/admin-api">Try it out - API Component "Admin"</a><br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a><br/>
&rarr; Read about "<a href="./Schema-definition">Schema Definition</a>"</p>

<hr/>
<p>[<a href='#EndpointTag_Metrics'>Metrics</a>] | [<a href='#EndpointTag_Schema'>Schema</a>]
<hr/>
<h2 id="EndpointTag_Metrics">Metrics <a href="#top">&uarr;</a></h2>
<table>
            <tr>
              <td width=5%>GET</td>
              <td width=20%>Get metrics from your system</td>
              <td width=75%>... returns the total number of documents (objects) in your tenant and their total size. These metrics are cached for 30 minutes after the first GET. The <i>analysisTime</i> return parameter provides the exact point in time of the metrics calculation.<br/><code>.../admin/metrics</code></td>
            </tr>
</table>
<h2 id="EndpointTag_Schema">Schema <a href="#top">&uarr;</a></h2>
<table>
            <tr>
              <td width=5%>GET</td>
              <td width=20%>Retrieve your Schema</td>
              <td width=75%>... returns the raw schema of the tenant (XML) belonging to you as the logged on user<br/><code>.../admin/schema</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/get-from-yuuvis%C2%AE/Get-Tenant-Schema-Raw">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/get-from-yuuvis%C2%AE/Get-Tenant-Schema-Raw">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/get-from-yuuvis%C2%AE/Get-Tenant-Schema-Raw">Java call</a></td>
            </tr>
            <tr>
              <td>POST</td>
              <td>Validate your Schema</td>
              <td>... validates a schema and returns a list of validation error messages, if any<br/><code>.../admin/schema/validate</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/post-to-yuuvis%C2%AE/Post-Schema-Validate">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/post-to-yuuvis%C2%AE/Post-Schema-Validate">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/post-to-yuuvis%C2%AE/Post-Schema-Validate">Java call</a></td>
            </tr>
            <tr>
              <td>POST</td>
              <td>Update your Schema</td>
              <td>... validates your schema first, before it will completely overwrites the existing one. If the schema is not valid, no update takes place<br/><code>.../admin/schema</code><br/>&rarr; <a href="https://github.com/yuuvis/Python-calls/tree/master/post-to-yuuvis%C2%AE/Post-Schema-Update">Python call</a> | <a href="https://github.com/yuuvis/JavaScript-calls/tree/master/JQuery/post-to-yuuvis%C2%AE/Post-Schema-Update">Java Script call</a> | <a href="https://github.com/yuuvis/Java-calls/tree/master/post-to-yuuvis%C2%AE/Post-Schema-Update">Java call</a></td>
            </tr>
</table>