<h1>CMIS-Based Query Language</h1>
<p id="top">&rarr; "<a href="https://developer.yuuvis.com/Apis/Endpoints/dms-core-api">Try it out - API Component "YADB"</a> ("POST search documents by search query" endpoint)"<br/>
&rarr; check GitHub <a href="https://github.com/yuuvis/Python-calls">Python calls</a> | <a href="https://github.com/yuuvis/JavaScript-calls">Java Script calls</a> | <a href="https://github.com/yuuvis/Java-calls">Java calls</a> | <a href="https://github.com/yuuvis/Postman">Postman collection</a></p>
<hr/>
<p>The query language based on Content Management Interoperability Services (<a href="https://www.oasis-open.org/standards#cmisv1.1" target="_blank">CMIS</a>) serves to standardize requests using yuuvis<sup>®</sup> Ultimate. It consists of a subset of the <a href="https://en.wikipedia.org/wiki/SQL-92" rel="nofollow" target="_blank">SQL-92 grammar</a>, augmented by a syntax for requesting fulltext. Thus, the CMIS query language provides a relational view of the data. A query is structured as follows</p>
<p><b>Query structure</b>
   <em>SELECT [virtual column list] FROM [virtual table names] WHERE [<a href='#CMIS-BasedQueryLanguage-QuerieswithConditions'>conditions</a>] ORDER BY [sorting specification]</em>
</p>
<p>The virtual columns requested in the <em>SELECT</em> correspond to the CMIS properties (metadata fields).
<ul>
   <li>Use * as <em>virtual column list</em> to query all metadata fields</li>
   <li>It is possible to use the <em>SCORE()</em> function in the <em>virtual columns list</em></li>
</ul>
<p>The <em>virtual tables requested</em> in the <em>FROM</em> clause correspond to object types of the document management system (DMS)<br/>Note that currently only the query of a single object type is supported.</p>
<div>
   <ul>
      <li><a href='#CMIS-BasedQueryLanguage-SimpleSELECTQueries'>Simple SELECT Queries</a></li>
      <li><a href='#CMIS-BasedQueryLanguage-QuerieswithAliases'>Queries with Aliases</a></li>
      <li><a href='#CMIS-BasedQueryLanguage-QuerieswithConditions'>Queries with Conditions</a> (<a href='#CMIS-BasedQueryLanguage-Examples'>Operators and Predicates</a> | <a href='#CMIS-BasedQueryLanguage-WildcardExample'>Wildcards</a> | <a href='#CMIS-BasedQueryLanguage-Full-TextSearchExamples'>Full-Text Search</a>)</li>
      <li><a href='#CMIS-BasedQueryLanguage-SortingwithORDERBY'>Sorting with ORDER BY</a></li>
      <li><a href='#CMIS-BasedQueryLanguage-Aggregations(COUNT(*),GROUPBY)'>Aggregations (COUNT(*), GROUP BY)</a></li>
      <li><a href='#CMIS-BasedQueryLanguage-ProvideddatefunctionsinWHEREclause'>Provided date functions in WHERE clause</a></li>
      <li><a href='#CMIS-BasedQueryLanguage-Queriesoncontentstreamfields'>Queries on contentstream fields</a></li>
      <li><a href='#CMIS-BasedQueryLanguage-Query-JSONformat'>Query - JSON format</a></li>
   </ul>
</div>
<h2 id="CMIS-BasedQueryLanguage-SimpleSELECTQueries">Simple SELECT Queries <a href="#top">&uarr;</a></h2>
<h3 id="CMIS-BasedQueryLanguage-QueriesOnObjectTypes">Queries on Object Types <a href="#top">&uarr;</a></h3>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all objects of type 'email'</b></div>
   <div>
      <pre>SELECT * FROM email;</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select the customer ID (custno) and the date (date) of all invoices (invoice).</b></div>
   <div>
      <pre>SELECT custno,date FROM invoice;</pre>
   </div>
</div>
<h3 id="CMIS-BasedQueryLanguage-QueriesOnSecondaryObjectTypes">Queries on Secondary Object Types (SOT) <a href="#top">&uarr;</a></h3>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all objects of secondary object type 'system:rmRetention'.</b></div>
   <div>
      <pre>SELECT * FROM system:rmRetention;</pre>
   </div>
</div>
<h2 id="CMIS-BasedQueryLanguage-QuerieswithAliases">Queries with Aliases <a href="#top">&uarr;</a></h2>
<p>Properties can be queried with an alias name. The values of these properties are returned in the result with the alias name. The alias can be specified by a space separated behind the property name or with the key word <b>AS</b> between property name and alias name.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Alias without keyword: Select the customer ID (custno) with alias c and the date (date) with alias d of all invoices (invoice).</b></div>
   <div>
      <pre>SELECT custno c,date d FROM invoice;</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Alias with keyword: Select the customer ID (custno) with alias c and the date (date) with alias d of all invoices (invoice).</b></div>
   <div>
      <pre>SELECT custno AS k,date AS d FROM invoice;</pre>
   </div>
</div>
<h2 id="CMIS-BasedQueryLanguage-QuerieswithConditions">Queries with Conditions <a href="#top">&uarr;</a></h2>
<h3 id="CMIS-BasedQueryLanguage-Examples">Operators and Predicates <a href="#top">&uarr;</a></h3>
<p>In the <strong>WHERE</strong> clause, conditions can be formulated and combined with logical operators. The following operators are supported:</p>
<ul>
   <li>comparison operators: <strong>&lt;</strong>,<strong> &gt;</strong>,<strong> &lt;=</strong>,<strong> &gt;=</strong>,<strong> &lt;&gt;</strong>, <strong>=</strong></li>
   <li>join operators: <strong>AND</strong>, <strong>OR</strong>, <strong>NOT</strong></li>
   <li>additional predicates: <strong>LIKE</strong>, <strong>IN</strong>, <strong>NULL</strong></li>
</ul>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where the invoice amount (amount) is greater than 100.</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE amount&gt;100;</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where the invoice amount (amount) is greater than 100 and the supplier (lieferant) is 'ACME'.</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE amount&gt;100 AND lieferant=&#39;ACME&#39;;</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where the invoice amount (amount) is greater than 100 or less than 10 and the supplier (lieferant) is either 'ACME', 'OS' or 'ICH'.</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE (amount&gt;100 OR amount&lt;10) AND lieferant IN (&#39;ACME&#39;,&#39;OS&#39;,&#39;ICH&#39;);</pre>
   </div>
</div>
<h3 id="CMIS-BasedQueryLanguage-WildcardExample">Wildcards <a href="#top">&uarr;</a></h3>
<p>Wildcard characters are used with the <strong>LIKE</strong> operator. There are two wildcards used in conjunction with the LIKE operator:</p>
<ul>
   <li>% - The percent sign represents zero, one, or multiple characters</li>
   <li>_ - The underscore represents a single character</li>
</ul>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where the supplier (lieferant) starts with 'ACM' and the index data field 'amount' is not NULL</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE lieferant LIKE &#39;ACM%&#39; AND amount IS NOT NULL;</pre>
   </div>
</div>
<h3 id="CMIS-BasedQueryLanguage-Full-TextSearchExamples">Full-Text Search <a href="#top">&uarr;</a></h3>
<p>At the moment, there is a shortlist of stop words that will <strong>NOT</strong> be indexed.</p>
<p><b>Some Examples</b></p>
<table>
   <tr>
      <td>and</td>
      <td>is</td>
      <td>the</td>
   </tr>
   <tr>
      <td>hello</td>
      <td>it</td>
      <td>ok</td>
   </tr>
   <tr>
      <td>to</td>
      <td>too</td>
      <td></td>
   </tr>
</table>
<p><a href="https://apimgmtsthowrvtr8afgvonq.blob.core.windows.net/content/MediaLibrary/API%20post%20call/stopwords_en-1.txt">Full list of Stop Words</a></p>
<p>To perform full-text search, use <strong>CONTAINS</strong> in the <strong>WHERE</strong> clause.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where in fulltext either 'reminder', 'discount' or 'delay' was found.</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE CONTAINS(&#39;reminder discount delay&#39;);</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where the invoice amount (amount) is greater than 1000 and in fulltext either 'reminder', 'discount' or 'delay' was found.</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE amount&gt;1000 AND CONTAINS(&#39;reminder discount delay&#39;);</pre>
   </div>
</div>
<br/>
<p>The <strong>SCORE</strong> function returns the score values produced by the <strong>CONTAINS</strong> function in the SEARCH_SCORE field. The score value is a relative ranking, with values in the range of 0 to 1 and increases with the relevance. The <strong>SCORE</strong> function can also be queried with an alias name.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) and their score value where the invoice amount (amount) is greater than 1000 and in fulltext either 'reminder', 'discount' or 'delay' was found.</b></div>
   <div>
      <pre>SELECT *,SCORE() FROM invoice WHERE amount&gt;1000 AND CONTAINS(&#39;reminder discount delay&#39;);</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>With alias: Select all invoices (invoice) and their score value where the invoice amount (amount) is greater than 1000 and in fulltext either 'reminder', 'discount' or 'delay' was found.</b></div>
   <div>
      <pre>SELECT *,SCORE() score FROM invoice WHERE amount&gt;1000 AND CONTAINS(&#39;reminder discount delay&#39;);</pre>
   </div>
</div>
<br/>
<p>Full-text search only in certain fields</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) and their score value where the field 'status' either contains 'reminder', 'discount' or 'delay'.</b></div>
   <div>
      <pre>SELECT *,SCORE() FROM invoice WHERE status CONTAINS(&#39;reminder discount delay&#39;);</pre>
   </div>
</div>
<h2 id="CMIS-BasedQueryLanguage-SortingwithORDERBY">Sorting with ORDER BY <a href="#top">&uarr;</a></h2>
<p>To sort the result list, use the <strong>ORDER BY</strong> clause.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where the invoice amount (amount) is greater than 1000, with the result list sorted in descending order of the invoice amount.</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE amount&gt;1000 ORDER BY amount DESC;</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) where the invoice amount (amount) is greater than 1000, with the result list sorted in descending order of the invoice amount and in ascending order of the date (date).</b></div>
   <div>
      <pre>SELECT * FROM invoice WHERE amount&gt;1000 ORDER BY amount DESC, date ASC;</pre>
   </div>
</div>
<br/>
<p>In <strong>ORDER BY</strong> clauses, you can use the alias names given in the column definitions.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select the invoice amount (amount) with alias a of all invoices (invoice) where the invoice amount (amount) is greater than 1000, with the result list sorted in descending order of the alias a (invoice amount).</b></div>
   <div>
      <pre>SELECT amount a FROM invoice WHERE amount&gt;1000 ORDER BY a DESC;</pre>
   </div>
</div>
<br/>
<p>To sort by the score value, you must assign an alias name to the SCORE () function.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select all invoices (invoice) and their score value where the field 'status' either contains 'reminder', 'discount' or 'delay', with the result list sorted in ascending order of alias s (score value).</b></div>
   <div>
      <pre>SELECT *,SCORE() s FROM invoice WHERE status CONTAINS(&#39;reminder discount delay&#39;) ORDER BY s ASC;</pre>
   </div>
</div>
<h2 id="CMIS-BasedQueryLanguage-Aggregations(COUNT(*),GROUPBY)">Aggregations (COUNT(*), GROUP BY) <a href="#top">&uarr;</a></h2>
<p>To determine the number of objects with special properties, queries can be aggregated. All objects with the same entry in the field specified after the GROUP BY clause are summarized. The number of objects is returned to the field 'OBJECT_COUNT' without the assignment of aliases.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select the number of objects (system:object) with type specification, aggregated by the type of the object.</b></div>
   <div>
      <pre>SELECT COUNT(*),type FROM system:object GROUP BY type;</pre>
   </div>
</div>
<br/>
<p>It is also possible to aggregate several fields. In this case, all combinations of the fields mentioned are returned.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select the number of objects (system:object) with type and title specification, aggregated by the type and title of the object.</b></div>
   <div>
      <pre>SELECT COUNT(*),type,title FROM system:object GROUP BY type,title;</pre>
   </div>
</div>
<br/>
<p>The <strong>GROUP BY</strong> function can be used without the <strong>COUNT(*)</strong> function. Then all combinations of the mentioned fields are returned without their numbers.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select 'type' of all objects (system:object), aggregated by the type of the object.</b></div>
   <div>
      <pre>SELECT type FROM system:object GROUP BY type;</pre>
   </div>
</div>
<br/>
<p>To sort the result list of an aggregation, use the  <strong>ORDER BY</strong> clause, with or without alias.<br/></p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select the number of objects (system:object) with type specification, aggregated by the type of the object, with the result list sorted in ascending order of 'type'.</b></div>
   <div>
      <pre>SELECT COUNT(*),type FROM system:object GROUP BY type ORDER BY type ASC;</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>With alias: Select the number and 'type' with alias 't' of all objects (system:object), aggregated by 'type', with the result list sorted in descending order of alias t (type).</b></div>
   <div>
      <pre>SELECT COUNT(*),type t FROM system:object GROUP BY type ORDER BY t DESC;</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Select the number with alias 'c' and 'type' of all objects (system:object), aggregated by 'type', with the result list sorted in descending order of alias c (number of objects).</b></div>
   <div>
      <pre>SELECT COUNT(*) c,type FROM system:object GROUP BY type ORDER BY c DESC;</pre>
   </div>
</div>
<h2 id="CMIS-BasedQueryLanguage-ProvideddatefunctionsinWHEREclause">Provided date functions in WHERE clause <a href="#top">&uarr;</a></h2>
<p>The query language provides some frequently used time and time span functions for WHERE clauses.</p>
<ul>
   <li><strong>now()</strong> - a date field contains the current exact time stamp (down to the milisecond)</li>
   <li><strong>today()</strong> - a date field contains today's date</li>
   <li><strong>yesterday()</strong> - a date field contains yesterday's date</li>
   <li><strong>thisweek()</strong> - a date field contains this week's date, a week starts on moday and ends on sunday</li>
   <li><strong>lastweek()</strong> - a date field contains last week's date, a week starts on moday and ends on sunday</li>
   <li><strong>thismonth()</strong> - a date field contains this month's date</li>
   <li><strong>lastmonth()</strong> - a date field contains last month's date</li>
   <li><strong>thisyear()</strong> - a date field contains this year's date</li>
   <li><strong>lastyear()</strong> - a date field contains last year's date</li>
   <li><strong>dateadd(interval,number,date)</strong> - this function offsets an input <em>date</em> value by a specified <em>number</em> value (as a signed integer) of a given <em>interval</em> type, and then returns that modified value.</li>
        <ul>
            <li><em>date</em> is a valid ISO8601 date value or a function which delivers a valid ISO8601 date value</li>
            <li><em>number</em> can be a positiv or negative integer value</li>
            <li>valid <em>interval</em> values are:</li>
                <ul>
                    <li>year, yyyy, yy = Year</li>
                    <li>quarter, qq, q = Quarter</li>
                    <li>month, mm, m = month</li>
                    <li>dayofyear = Day of the year</li>
                    <li>day, dy, y = Day</li>
                    <li>week, ww, wk = Week</li>
                    <li>weekday, dw, w = Weekday</li>
                    <li>hour, hh = hour</li>
                    <li>minute, mi, n = Minute</li>
                    <li>second, ss, s = Second</li>
                    <li>millisecond, ms = Millisecond</li>
            </ul>
        </ul>
</ul>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Usage</b></div>
   <div>
      <pre>SELECT ... FROM ... WHERE system:creationDate IN today();</pre>
   </div>
</div>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Examples</b></div>
   <div>
      <pre>SELECT contentStreamId, fileName, repositoryId FROM system:object WHERE system:creationDate IN lastmonth();
SELECT * FROM document WHERE system:creationDate in dateadd(day,3,now());
SELECT * FROM document WHERE system:lastModificationDate IN today() AND system:creationDate IN lastyear() ORDER BY system:creationDate DESC;
SELECT COUNT(*) c, system:creationDate FROM system:object WHERE system:creationDate IN thisyear() GROUP BY system:creationDate ORDER BY c DESC;</pre>
   </div>
</div>
<h2 id="CMIS-BasedQueryLanguage-Queriesoncontentstreamfields">Queries on contentstream fields <a href="#top">&uarr;</a></h2>
<p>Additional to property fields of a DMS object, all contentstream fields can be queried in SELECT statements as described above. The following queriable contentstream fields exist:</p>
<ul>
   <li><strong>contentStreamId</strong>- the ID of the contentstream</li>
   <li><strong>repositoryId</strong>- the ID of the repository the content is stored in</li>
   <li><strong>mimeType</strong> - the mime type of the content</li>
   <li><strong>fileName</strong> - the file name of the content</li>
   <li><strong>length</strong> - the length in bytes of the file</li>
   <li><strong>range</strong> - for compound documents the byte range which represents the object content in the file </li>
   <li><strong>digest</strong> - the sha256 hash of the content</li>
   <li><strong>archivePath</strong> - the file path within an archive</li>
</ul>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Examples</b></div>
   <div>
      <pre>SELECT contentStreamId, fileName, repositoryId FROM system:object;
SELECT * FROM document WHERE mimeType=&#39;message/rfc822&#39; ORDER BY title DESC;
SELECT COUNT(*) c, fileName FROM system:object GROUP BY fileName ORDER BY c DESC;</pre>
   </div>
</div>
<h2 id="CMIS-BasedQueryLanguage-Query-JSONformat">Query - JSON format <a href="#top">&uarr;</a></h2>
<p>A search can be called by HTTP POST Endpunkt /api/dms-core/objects/search by giving the following JSON-structure:</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Input JSON with use of parameters</b></div>
   <div>
      <pre>{
  &quot;query&quot; : {
    &quot;statement&quot; : &quot;SELECT * from sysemail WHERE email = @emailAddress AND sysfrom IN @from&quot;,
    &quot;skipCount&quot; : 0,         										// optional for Paging
    &quot;maxItems&quot; : 50,         										// optional for Paging
	&quot;useCache&quot; : true,       										// optional
	&quot;handleDeletedDocuments&quot; : &quot;DELETED_DOCUMENTS_EXCLUDE&quot;,			// optional DELETED_DOCUMENTS_INCLUDE | DELETED_DOCUMENTS_ONLY | DELETED_DOCUMENTS_EXCLUDE default: DELETED_DOCUMENTS_EXCLUDE 
 	&quot;parameters&quot;: {													// optional, only if @ Parameter occurs in statement 
		&quot;emailAddress&quot;: &quot;info@optimal-systems.de&quot;,
		&quot;from&quot;: &quot;(&#39;hallo@huhu.de&#39;,&#39;info@huhu.de&#39;)&quot;
	}
 }
}</pre>
   </div>
</div>
<p>The field <em>statement</em> contains the SQL query, <em>skipCount</em> (default: 0) defines the number of skipped objects, from with the <em>maxItems</em> (default: 50) number of found objects will be delivered. This defines the paging of the search call. The field <em>useCache</em> (default: true) defines if caching will be used. Within a default search, all objects marked as deleted will be excluded (<em>DELETED_DOCUMENTS_EXCLUDE</em>). By using the optional field <em>handleDeletedDocuments</em> this behaviour can be changed in including this objects  (<em>DELETED_DOCUMENTS_INCLUDE</em>) or delivering only deleted objects (<em>DELETED_DOCUMENTS_ONLY</em>).</p>
<h3 id="CMIS-BasedQueryLanguage-UsageOfParameters">Usage of parameters <a href="#top">&uarr;</a></h3>
<p>Within a SQL statement two predefined parameters can be referenced. By <em>@userId</em> the ID of the actual user (taken from the user session) and by <em>@userRoles</em> the roles of the actual user (also taken from the user session) can be referenced for replacement at runtime.</p>
<div style="border-width: 1px;">
   <div style="border-bottom-width: 1px;"><b>Input JSON with use of @userId and @userRoles parameters</b></div>
   <div>
      <pre>{
  &quot;query&quot; : {
    &quot;statement&quot; : &quot;SELECT * from system:object WHERE system:createdBy = @userId AND system:roles IN @userRoles&quot;
 }
}</pre>
   </div>
</div>
<p>The JSON field <em>parameters </em>can be used to define parameter (reserved names: <em>userRoles, userId</em>) values which can be referenced by @&lt;parameter&gt; within a preformed sql statement for replacement at runtime. The reserved parameter names <em>userRoles, userId</em> cannot be used for own definition of a parameter. A given definition under this names affects an exception.</p>
<div style="border-width: 1px;"></div>
<div style="border-bottom-width: 1px;"><b>Input JSON with use of parameters</b></div>
<div>
   <pre>{
  &quot;query&quot; : {
    &quot;statement&quot; : &quot;SELECT * from system:object WHERE email = @emailAddress AND email:from IN @from&quot;,
 	&quot;parameters&quot;: {													// optional, only if @ Parameter occurs in statement 
		&quot;emailAddress&quot;: &quot;info@optimal-systems.de&quot;,
		&quot;from&quot;: &quot;(&#39;hallo@huhu.de&#39;,&#39;info@huhu.de&#39;)&quot;
	}
 }
}</pre>
</div>