**Interwiki links** are links to pages of other projects, using a
prefixed internal link style.

Interwiki links make it possible, to link to pages of (e.g.) Wikipedia,
Wikibooks, Wikinews etc. or to your wiki-project in different languages
(see [Manual:Wiki family](Manual:Wiki_family "wikilink")).

A link like `[[Wikipedia:Main_Page|Wikipedia:Main Page]]` will appear
like this: [Wikipedia:Main Page](Wikipedia:Main_Page "wikilink") and
redirect you to Wikipedia's Main Page.

## Interwiki links to other projects

### Default

Several Wikimedia-Projects (and others) are ready for interwiki linking
by default, so you can use them without editing your database. Note that
wikipedia was only added as one of the interwiki defaults since v1.10

The following are some examples of interwiki prefixes which are
available by default:

<table>
<tbody>
<tr class="odd">
<td><p>align="center"|<strong>prefix</strong></p></td>
<td><p>align="center"|<strong>destination URL</strong></p></td>
<td><p>align="center"|<strong>usage example</strong></p></td>
</tr>
<tr class="even">
<td><p>commons</p></td>
<td><p>http://commons.wikimedia.org/wiki/</p></td>
<td><p><code>[[commons:MediaWiki|commons:MediaWiki]]</code></p></td>
</tr>
<tr class="odd">
<td><p>mediazilla</p></td>
<td><p>http://bugzilla.wikimedia.org/</p></td>
<td><p><code>[[mediazilla:1209|mediazilla:1209]]</code></p></td>
</tr>
<tr class="even">
<td><p>meta</p></td>
<td><p>http://meta.wikimedia.org/wiki/</p></td>
<td><p><code>[[meta:Main_Page|meta:Main Page]]</code></p></td>
</tr>
<tr class="odd">
<td><p>mw</p></td>
<td><p>http://www.mediawiki.org/wiki/</p></td>
<td><p><code>[[mw:Help:Contents|mw:Help:Contents]]</code></p></td>
</tr>
<tr class="even">
<td><p>wikibooks</p></td>
<td><p>http://en.wikibooks.org/wiki/</p></td>
<td><p><code>[[wikibooks:Main_Page|wikibooks:Main Page]]</code></p></td>
</tr>
<tr class="odd">
<td><p>wikimedia</p></td>
<td><p>http://wikimediafoundation.org/wiki/</p></td>
<td><p><code>[[wikimedia:Main_Page|wikimedia:Main Page]]</code></p></td>
</tr>
<tr class="even">
<td><p>wikinews</p></td>
<td><p>http://en.wikinews.org/wiki/</p></td>
<td><p><code>[[wikinews:Main_Page|wikinews:Main Page]]</code></p></td>
</tr>
<tr class="odd">
<td><p>wikiquote</p></td>
<td><p>http://en.wikiquote.org/wiki/</p></td>
<td><p><code>[[wikiquote:Main_Page|wikiquote:Main Page]]</code></p></td>
</tr>
<tr class="even">
<td><p>wikisource</p></td>
<td><p>http://en.wikisource.org/wiki/</p></td>
<td><p><code>[[wikisource:Main_Page|wikisource:Main Page]]</code></p></td>
</tr>
<tr class="odd">
<td><p>wikispecies</p></td>
<td><p>http://species.wikimedia.org/wiki/</p></td>
<td><p><code>[[wikispecies:Main_Page|wikispecies:Main Page]]</code></p></td>
</tr>
<tr class="even">
<td><p>wiktionary</p></td>
<td><p>http://en.wiktionary.org/wiki/</p></td>
<td><p><code>[[wiktionary:Main_Page|wiktionary:Main Page]]</code></p></td>
</tr>
<tr class="odd">
<td><p>wikipedia</p></td>
<td><p>http://en.wikipedia.org/wiki/</p></td>
<td><p><code>[[wikipedia:Main_Page|wikipedia:Main Page]]</code></p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

### Adding a new website for interwiki linking

For setting up interwiki links, you might need to edit the database.
Alternatively you might prefer to install an [Interwiki
extension](:Category:Interwiki_extensions "wikilink").

(Advanced users of PostgreSQL use
`INSERT INTO interwiki (iw_prefix, iw_url, iw_local, iw_trans) VALUES ('w', '`[`http://en.wikipedia.org/wiki/$1`](http://en.wikipedia.org/wiki/$1)`', 1, 0);`)

-   Export the database table 'interwiki' then add to the end of the
    table the following kayakwiki example...
-   ('kayakwiki', 'http://en.kayakwiki.org/index.php/$1', 1, 0);

-   Import the database table 'interwiki'
-   To test it: Go to your site, create an article, with the following
    content.
-   \[\[kayakwiki:Places\|\]\] will display a link to the 'Places' page
    on KayakWiki.org (the url http://en.kayakwiki.org/index.php/Places)

As the Wikipedia isn't set up by default in version 1.9 and before, you
might want to add it (and other projects of your need).

The fields of the `interwiki` database table are as follows:

-   **`iw_prefix`**: choose a prefix, which is used for interwiki
    linking, e.g. "wikipedia" for linking to Wikipedia.

-   **`iw_url`**: enter the project's URL, e.g.
    `http://en.wikipedia.org/wiki/$1` for Wikipedia. Don't forget the
    `$1` as it is replaced with the article's name you are linking to
    (`[[Wikipedia:Main_Page|Wikipedia:Main Page]]` links to
    `http://en.wikipedia.org/wiki/`**`Main_Page`**).
    :

<!-- -->

-   **`iw_local`**: if 1, your wiki will redirect even external links of
    the form iw_prefix:title, not only those from its own pages. you
    need this if you want to use the redirect functionality from outside
    your wiki or other wikis use your transwiki functions for nested
    transwiki links (like <http://en.wikipedia.org/wiki/fr:Accueil>)
-   **`iw_trans`**: "transwiki transclusion" - set to 1 if you want to
    use pages from the other wiki as templates. You will also need to
    set [$wgEnableScaryTranscluding =
    true](Manual:$wgEnableScaryTranscluding "wikilink") in your
    *LocalSettings.php*

## Interwiki links to other languages

![](M-en-interwiki_lang.png "fig:M-en-interwiki_lang.png") If you have
installed a [Wiki family](Manual:Wiki_family "wikilink"), you can link
from an article in English to an article in German (if you have a German
project, too). You can set up MediaWiki, to show those links in the
sidebar, just below the toolbox.

In your filesystem, there is a subfolder of your MediaWiki installation,
called "languages". Go there and have a look at "`Names.php`" as it
contains a list of known languages and their prefixes. E.g. you want to
add your German project, search "`Names.php`" for "Deutsch" and note the
prefix "de".

If you know the "right" prefix, edit your database by adding a new line
to table `interwiki`:

-   **`iw_prefix`**: language-prefix (e.g. "de" for German), which is
    listed in "`Names.php`"
-   **`iw_url`**: URL to your wiki-project (e.g.
    `http://de.your-wiki.org/index.php/$1`)
-   **`iw_local`**: *same as above "Adding More"*
-   **`iw_trans`**: *same as above "Adding More"*

Now, you can link an article to the same in other languages. Adding
`[[de:Hauptseite|de:Hauptseite]]` on your english Main_Page will create
a link "Deutsch" below the toolbox, which leads to the Main_Page of the
German wiki (Hauptseite).

Note, that this link is shown in Sidebar's section, **only**, and not
inside of the article. If you want to create a link inside of the text,
you have to add a colon previous to the prefix:
`[[:de:Hauptseite|:de:Hauptseite]]`.

## See also

-   [Extension:SpecialInterwiki](Extension:SpecialInterwiki "wikilink")

## External links

[Interwiki linking](Category:Help "wikilink")
[Category:Interwiki](Category:Interwiki "wikilink")