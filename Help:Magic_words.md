**Magic words** are strings of text that MediaWiki associates with a
return value or function, such as time, site details, or page names.
This page is about usage of standard magic words; for a technical
reference, see [Manual:Magic words](Manual:Magic_words "wikilink").

## General notes

-   **Inheritance:** page-dependent magic words will affect or return
    data about the current page, regardless of whether it is in the page
    code or a transcluded template.

## Behaviour switches

A behaviour switch controls the layout of the page. They are written as
a magic word wrapped with double underscores.

<table>
<thead>
<tr class="header">
<th><p>| Word</p></th>
<th><p>| Description</p></th>
<th><p>| Versions</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>colspan="3"| <strong>Table of contents</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>__NOTOC__</p></td>
<td><p>Hides the table of contents (TOC).</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>__FORCETOC__</p></td>
<td><p>Forces the table of content to appear at its normal position (above the first header).</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>__TOC__</p></td>
<td><p>Places a table of contents at the word's current position (overriding __NOTOC__). If this is used multiple times, the table of contents will appear at the first word's position.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>colspan="3"| <strong>Editing</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>__NOEDITSECTION__</p></td>
<td><p>Hides the section edit links beside headings.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>__NEWSECTIONLINK__</p></td>
<td><p>Adds a link ((<a href="MediaWiki:Addsection" title="wikilink">"+" by default</a>) beside the "edit" tab for adding a new section on a non-talk page (see <a href="m:Help:Section#Adding_a_section_at_the_end" title="wikilink">m:Help:Section#Adding a section at the end</a>).</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="even">
<td><p>colspan="3"| <strong>Categories</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>__NOGALLERY__</p></td>
<td><p>Used on a category page, replaces thumbnails in the category view with normal links.</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="even">
<td><p>__HIDDENCAT__</p></td>
<td><p>Used on a category page, hides the category from the lists of categories in its members and parent categories (there is an option in the <a href="Help:Preferences" title="wikilink">user preferences</a> to show them).</p></td>
<td><p>1.13+</p></td>
</tr>
<tr class="odd">
<td><p>colspan="3"| <strong>Language conversion</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>__NOCONTENTCONVERT__<br />
__NOCC__</p></td>
<td><p>On wikis with language variants, don't perform any content language conversion (character and phase) in article display; for example, only show Chinese (zh) instead of variants like zh_cn, zh_tw, zh_sg, or zh_hk.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>__NOTITLECONVERT__<br />
__NOTC__</p></td>
<td><p>On wikis with language variants, don't perform language conversion on the title (all other content is converted).</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>colspan="3"| <strong>Other</strong></p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>__END__</p></td>
<td><p>Explicitly marks the end of the article, to prevent MediaWiki from removing trailing whitespace. Removed in <a href="rev:19213" title="wikilink">19213</a>.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>__START__</p></td>
<td><p>No effect.</p></td>
<td></td>
</tr>
</tbody>
</table>

## Variables

The syntax of variables is similar to
[templates](Help:Templates "wikilink"), but capitalized to help avoid
conflicts. If a template has the same name and case as a variable, the
variable will be used. Usage of the template can be forced by adding the
"msg:" modifier (for example, "`{{msg:CURRENTYEAR}}`"). In some cases,
adding parameters will force the parser to treat a variable as a
template; for example, `{{CURRENTDAYNAME|x}}` tries to transclude
"Template:CURRENTDAYNAME".

### Date & time

The following variables return the current date and time according to
the user's timezone [preferences](Special:Preferences "wikilink"),
defaulting to the UTC timezone.

Due to MediaWiki and browser caching, these variables frequently show
when the page was *cached* rather than the current time.

<table>
<thead>
<tr class="header">
<th><p>| Variable</p></th>
<th><p>| Output</p></th>
<th><p>| Description</p></th>
<th><p>| Versions</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>colspan="4"| <strong>Year</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{CURRENTYEAR}}</p></td>
<td></td>
<td><p>Year</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>colspan="4"| <strong>Month</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{CURRENTMONTH}}</p></td>
<td></td>
<td><p>Month (zero-padded number)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{CURRENTMONTHNAME}}</p></td>
<td></td>
<td><p>Month (name)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{CURRENTMONTHNAMEGEN}}</p></td>
<td></td>
<td><p>Month (<a href="http://en.wikipedia.org/wiki/genitive">genitive form</a>)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{CURRENTMONTHABBREV}}</p></td>
<td></td>
<td><p>Month (abbreviation)</p></td>
<td><p>1.5+</p></td>
</tr>
<tr class="even">
<td><p>colspan="4"| <strong>Day</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{CURRENTDAY}}</p></td>
<td></td>
<td><p>Day of the month (unpadded number)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{CURRENTDAY2}}</p></td>
<td></td>
<td><p>Day of the month (zero-padded number)</p></td>
<td><p>1.6+</p></td>
</tr>
<tr class="odd">
<td><p>{{CURRENTDOW}}</p></td>
<td></td>
<td><p>Day of the week (unpadded number)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{CURRENTDAYNAME}}</p></td>
<td></td>
<td><p>Day of the week (name)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>colspan="4"| <strong>Time</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{CURRENTTIME}}</p></td>
<td></td>
<td><p>Time (24-hour HH:mm format)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{CURRENTHOUR}}</p></td>
<td></td>
<td><p>Hour (24-hour zero-padded number)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>colspan="4"| <strong>Other</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{CURRENTWEEK}}</p></td>
<td></td>
<td><p>Week (number)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{CURRENTTIMESTAMP}}</p></td>
<td></td>
<td><p><a href="w:ISO_8601" title="wikilink">ISO 8601</a> time stamp</p></td>
<td><p>1.7+</p></td>
</tr>
</tbody>
</table>

The following variables do the same as the above, but using the site's
local timezone instead of user preferences and UTC:

-   {{LOCALYEAR}}
-   {{LOCALMONTH}}
-   {{LOCALMONTHNAME}}
-   {{LOCALMONTHNAMEGEN}}
-   {{LOCALMONTHABBREV}}
-   {{LOCALDAY}}
-   {{LOCALDAY2}}
-   {{LOCALDOW}}
-   {{LOCALDAYNAME}}
-   {{LOCALTIME}}
-   {{LOCALHOUR}}
-   {{LOCALWEEK}}
-   {{LOCALTIMESTAMP}}

### Technical metadata

Revision variables return data about the **latest edit to the current
page**, even if viewing an older version of the page.

<table>
<thead>
<tr class="header">
<th><p>| Variable</p></th>
<th><p>| Output</p></th>
<th><p>| Description</p></th>
<th><p>| Versions</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>colspan="4"| <strong>Site</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{SITENAME}}</p></td>
<td></td>
<td><p>The wiki's site name ().</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{CURRENTVERSION}}</p></td>
<td></td>
<td><p>The wiki's MediaWiki version.</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="even">
<td><p>{{CONTENTLANGUAGE}}</p></td>
<td></td>
<td><p>The wiki's default interface language ()</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>colspan="4"| <strong>Latest revision to current page</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{REVISIONID}}</p></td>
<td></td>
<td><p>Unique ID</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{REVISIONDAY}}</p></td>
<td></td>
<td><p>Day edit was made (unpadded number)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{REVISIONDAY2}}</p></td>
<td></td>
<td><p>Day edit was made (zero-padded number)</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{REVISIONMONTH}}</p></td>
<td></td>
<td><p>Month edit was made (unpadded number)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{REVISIONYEAR}}</p></td>
<td></td>
<td><p>Year edit was made</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{REVISIONTIMESTAMP}}</p></td>
<td></td>
<td><p>Timestamp as of time of edit</p></td>
<td></td>
</tr>
</tbody>
</table>

### Statistics

Numbers returned by these variables contain number separators, but can
return raw numbers with the ":R" flag (for example, `{{NUMBEROFPAGES}}`
= and `{{NUMBEROFPAGES:R}}` = ). Use "\|R" for magic words that require
a parameter like PAGESINCATEGORY (for example `{{PAGESINCATEGORY:Help}}`
and `{{PAGESINCATEGORY:Help|R}}`).

<table>
<thead>
<tr class="header">
<th><p>| Variable</p></th>
<th><p>| Output</p></th>
<th><p>| Description</p></th>
<th><p>| Versions</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>colspan="4"| <strong>Entire wiki</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{NUMBEROFPAGES}}</p></td>
<td></td>
<td><p>Number of wiki pages.</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="odd">
<td><p>{{NUMBEROFARTICLES}}</p></td>
<td></td>
<td><p>Number of pages in main namespace.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{NUMBEROFFILES}}</p></td>
<td></td>
<td><p>Number of uploaded files.</p></td>
<td><p>1.5+</p></td>
</tr>
<tr class="odd">
<td><p>{{NUMBEROFEDITS}}</p></td>
<td></td>
<td><p>Number of page edits.</p></td>
<td><p><a href="rev:21319" title="wikilink">1.10+</a></p></td>
</tr>
<tr class="even">
<td><p>{{NUMBEROFUSERS}}</p></td>
<td></td>
<td><p>Number of registered users.</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="odd">
<td><p>{{NUMBEROFADMINS}}</p></td>
<td></td>
<td><p>Number of users in in the <em>sysop</em> <a href="Help:User_rights" title="wikilink">group</a>.</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="even">
<td><p>colspan="4"| <strong>Per namespace</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{PAGESINNS:2}}</p></td>
<td></td>
<td><p>Number of pages in the given <a href="Help:Namespaces" title="wikilink">namespace</a> (replace 2 with the relevant namespace ID). Disabled by default, enable with .</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="even">
<td><p>{{PAGESINNAMESPACE:2}}</p></td>
<td></td>
<td><p>Alias for <code>{{PAGESINNS}}</code>.</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="odd">
<td><p>colspan="4"| <strong>Other</strong></p></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{PAGESINCATEGORY:Help}}</p></td>
<td></td>
<td><p>Number of pages in the given <a href="Help:Categories" title="wikilink">category</a> (replace "Help" with the relevant category name).</p></td>
<td><p>1.13+</p></td>
</tr>
<tr class="odd">
<td><p>{{PAGESINCAT:Help}}</p></td>
<td></td>
<td><p>Alias for <code>{{PAGESINCATEGORY}}</code>.</p></td>
<td><p>1.13+</p></td>
</tr>
<tr class="even">
<td><p>{{PAGESIZE:Help:Magic_words}}</p></td>
<td></td>
<td><p>Returns the byte size of the specified page.</p></td>
<td><p><a href="rev:33551" title="wikilink">1.13+</a></p></td>
</tr>
</tbody>
</table>

### URL data

#### URLs

<table>
<thead>
<tr class="header">
<th><p>| Variable</p></th>
<th><p>| Output</p></th>
<th><p>| Description</p></th>
<th><p>| Versions</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>{{SERVER}}</p></td>
<td></td>
<td><p>domain URL ()</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{SERVERNAME}}</p></td>
<td></td>
<td><p>domain name ()</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{SCRIPTPATH}}</p></td>
<td></td>
<td><p>relative script path ()</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{localurl:<em>page name</em>}}<br />
{{localurl:page name|<em>query string</em>}}</p></td>
<td><p><br />
</p></td>
<td><p>relative path to title</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{fullurl:<em>page name</em>}}<br />
{{fullurl:page name|<em>query_string</em>}}</p></td>
<td><p><br />
</p></td>
<td><p>absolute path to title</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{filepath:<em>file name</em>}}<br />
{{filepath:file name|nowiki}}</p></td>
<td><p><br />
</p></td>
<td><p>absolute path to image or media file <em>(nowiki parameter currenty buggy)</em></p></td>
<td><p><strong><a href="rev:25854" title="wikilink">r25854</a></strong></p></td>
</tr>
</tbody>
</table>

#### Page names

<table>
<thead>
<tr class="header">
<th><p>| Variable</p></th>
<th><p>| Output</p></th>
<th><p>| Description</p></th>
<th><p>| Versions</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>{{FULLPAGENAME}}</p></td>
<td></td>
<td><p>Namespace and page title.</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{PAGENAME}}</p></td>
<td></td>
<td><p>Page title.</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{BASEPAGENAME}}</p></td>
<td></td>
<td><p>Page title excluding the current <a href="Help:Subpage" title="wikilink">subpage</a> and namespace ("Title" on "Title/foo").</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="even">
<td><p>{{SUBPAGENAME}}</p></td>
<td></td>
<td><p>The <a href="Help:subpage" title="wikilink">subpage</a> title ("foo" on "Title/foo").</p></td>
<td><p>1.6+</p></td>
</tr>
<tr class="odd">
<td><p>{{SUBJECTPAGENAME}}</p></td>
<td></td>
<td><p>The namespace and title of the associated content page.</p></td>
<td><p>1.7+</p></td>
</tr>
<tr class="even">
<td><p>{{TALKPAGENAME}}</p></td>
<td></td>
<td><p>The namespace and title of the associated talk page.</p></td>
<td><p>1.7+</p></td>
</tr>
</tbody>
</table>

The following are URL-encoded equivalents:

-   {{FULLPAGENAMEE}}
-   {{PAGENAMEE}}
-   {{BASEPAGENAMEE}}
-   {{SUBPAGENAMEE}}
-   {{SUBJECTPAGENAMEE}}
-   {{TALKPAGENAMEE}}

#### Namespaces

<table>
<thead>
<tr class="header">
<th><p>| Variable</p></th>
<th><p>| Output</p></th>
<th><p>| Description</p></th>
<th><p>| Versions</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>{{NAMESPACE}}</p></td>
<td></td>
<td><p>Namespace (name)</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{SUBJECTSPACE}}</p></td>
<td></td>
<td><p>Name of the associated content namespace</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{TALKSPACE}}</p></td>
<td></td>
<td><p>Name of the associated talk namespace</p></td>
<td></td>
</tr>
</tbody>
</table>

The following are URL-encoded equivalents:

-   {{NAMESPACEE}}
-   {{SUBJECTSPACEE}}
-   {{TALKSPACEE}}

`{{ns:}}` returns the localized namespace name for that number of
constant. The default values are:

<table>
<thead>
<tr class="header">
<th><p>| Usage</p></th>
<th><p>| Output</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>{{ns:-2}} or {{ns:Media}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:-1}} or {{ns:Special}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:0}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:1}} or {{ns:Talk}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:2}} or {{ns:User}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:3}} or {{ns:User_talk}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:4}} or {{ns:Project}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:5}} or {{ns:Project_talk}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:6}} or {{ns:Image}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:7}} or {{ns:Image_talk}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:8}} or {{ns:MediaWiki}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:9}} or {{ns:MediaWiki_talk}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:10}} or {{ns:Template}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:11}} or {{ns:Template_talk}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:12}} or {{ns:Help}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:13}} or {{ns:Help_talk}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>{{ns:14}} or {{ns:Category}}</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>{{ns:15}} or {{ns:Category_talk}}</p></td>
<td></td>
</tr>
</tbody>
</table>

[Variables](Category:Help "wikilink")