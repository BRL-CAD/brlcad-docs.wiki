There are four sorts of links in MediaWiki:

1.  internal links to other pages in the wiki
2.  external links to websites
3.  [inter-wiki links](Help:Interwiki_linking "wikilink") (links to
    other wikis)
4.  inter-language links to other language versions of the same wiki

To add an internal link, enclose the name of the page you want to link
to in double square brackets. When you save the page, you'll see the new
link pointing to your page. If the page exists already, it is displayed
in blue, empty pages are displayed in red. Selflinks to the current page
are not transformed in URLs but displayed in bold.

The first letter of the target page is automatically capitalized and
spaces are represented as underscores (typing an underscore in the link
will have a similar affect as typing a space, but is not recommended,
since the underscore will also be shown in the text).

## How to link

<table>
<tbody>
<tr class="odd">
<td><p>|<strong>Description</strong></p></td>
<td><p>|<strong>You type</strong></p></td>
<td><p>|<strong>You get</strong></p></td>
</tr>
<tr class="even">
<td><p>Internal link</p></td>
<td><p><code>[[Main_Page|Main Page]]</code></p></td>
<td><p><a href="Main_Page" title="wikilink">Main Page</a></p></td>
</tr>
<tr class="odd">
<td><p>Piped link</p></td>
<td><p><code>[[Main_Page|different text]]</code></p></td>
<td><p><a href="Main_Page" title="wikilink">different text</a></p></td>
</tr>
<tr class="even">
<td><p>Anchor link</p></td>
<td><p><code>[[#External_links|Anchor link]]</code></p></td>
<td><p><a href="#External_links" title="wikilink">Anchor link</a></p></td>
</tr>
<tr class="odd">
<td><p>External link</p></td>
<td><p><code>http://mediawiki.org</code></p></td>
<td><p><a href="http://mediawiki.org">http://mediawiki.org</a></p></td>
</tr>
<tr class="even">
<td><p>External link,<br />
different title</p></td>
<td><p><code>[http://mediawiki.org MediaWiki]</code></p></td>
<td><p><a href="http://mediawiki.org">MediaWiki</a></p></td>
</tr>
<tr class="odd">
<td><p>External link,<br />
unnamed</p></td>
<td><p><code>[http://mediawiki.org]</code></p></td>
<td><p><a href="http://mediawiki.org">1</a></p></td>
</tr>
<tr class="even">
<td><p>External link,<br />
same host unnamed</p></td>
<td><p><code>[http://{{SERVERNAME}}/pagename]</code></p></td>
<td><p>[<a href="http://">http://</a>/pagename]</p></td>
</tr>
<tr class="odd">
<td><p>Interwiki link</p></td>
<td><p><code>[[Wikipedia:MediaWiki|Wikipedia:MediaWiki]]</code></p></td>
<td><p><a href="Wikipedia:MediaWiki" title="wikilink">Wikipedia:MediaWiki</a></p></td>
</tr>
<tr class="even">
<td><p>mailto unnamed</p></td>
<td><p><code>[mailto:info@example.org]</code></p></td>
<td><p><a href="mailto:info@example.org">2</a></p></td>
</tr>
<tr class="odd">
<td><p>mailto named</p></td>
<td><p><code>[mailto:info@example.org info]</code></p></td>
<td><p><a href="mailto:info@example.org">info</a></p></td>
</tr>
<tr class="even">
<td><p>redirect</p></td>
<td><p><code>#REDIRECT [[Main_Page|Main Page]]</code></p></td>
<td><p>-&gt; <a href="Main_Page" title="wikilink">Main Page</a></p></td>
</tr>
</tbody>
</table>

[Links](Category:Help "wikilink")