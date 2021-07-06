MediaWiki knows some defined variables which can be used in texts. They
are rendered differently depending on the time, the site and the page.
Their syntax is similar to templates. If you want a page to show always
the current time, you use `{{CURRENTTIME}}`. To distinguish variables
from templates, most variables are capitalized.

<center>

<table>
<thead>
<tr class="header">
<th><p>|<strong>Description</strong></p></th>
<th><p>|<strong>You type</strong></p></th>
<th><p>|<strong>You get</strong></p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>colspan="3" | <strong>Date &amp; Wiki variables</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Current month</p></td>
<td><p>{{CURRENTMONTH}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Current month</p></td>
<td><p>{{CURRENTMONTHNAME}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Genitive form<br />
of current month name</p></td>
<td><p>{{CURRENTMONTHNAMEGEN}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Abbreviated month name</p></td>
<td><p>{{CURRENTMONTHABBREV}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Day of the month</p></td>
<td><p>{{CURRENTDAY}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Day of the week</p></td>
<td><p>{{CURRENTDOW}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Day of the week</p></td>
<td><p>{{CURRENTDAYNAME}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Week</p></td>
<td><p>{{CURRENTWEEK}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Year</p></td>
<td><p>{{CURRENTYEAR}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>current time</p></td>
<td><p>{{CURRENTTIME}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>numbers of articles in this Wiki</p></td>
<td><p>{{NUMBEROFARTICLES}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>numbers of uploaded files</p></td>
<td><p>{{NUMBEROFFILES}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>colspan="3" | <strong>Namespaces</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:-2}} or {{ns:Media}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:-1}} or {{ns:Special}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:1}} or {{ns:Talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:2}} or {{ns:User}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:3}} or {{ns:User_talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:4}} or {{ns:Project}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:5}} or {{ns:Project_talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:6}} or {{ns:Image}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:7}} or {{ns:Image_talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:8}} or {{ns:MediaWiki}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:9}} or {{ns:MediaWiki_talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:10}} or {{ns:Template}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:11}} or {{ns:Template_talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:12}} or {{ns:Help}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:13}} or {{ns:Help_talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>{{ns:14}} or {{ns:Category}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{ns:15}} or {{ns:Category_talk}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>colspan="3" | <strong>Server specific</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Sitename</p></td>
<td><p>{{SITENAME}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Servername</p></td>
<td><p>{{SERVERNAME}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Server</p></td>
<td><p>{{SERVER}}</p></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Script path</p></td>
<td><p>{{SCRIPTPATH}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Local part of the URL<br />
</p></td>
<td><p>{{localurl:pagename}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>{{localurl:pagename|<em>query string</em>}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>colspan="3" | <strong>Page related</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Pagename</p></td>
<td><p>{{PAGENAME}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Pagename<br />
(URL encoded)</p></td>
<td><p>{{PAGENAMEE}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Namespace</p></td>
<td><p>{{NAMESPACE}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Revision ID</p></td>
<td><p>{{REVISIONID}}</p></td>
<td></td>
</tr>
</tbody>
</table>

</center>

[Variables](Category:Help "wikilink")