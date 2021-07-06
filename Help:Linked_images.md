[Images](Help:Images "wikilink") on a MediaWiki wiki are designed to
link to the description page, so that licensing information, upload
history, contributors, and full resolution versions are immediately
available to the user when he or she clicks an image. In fact, MediaWiki
is designed to prevent manual manipulation of images in wikicode which
may circumvent this operation: The **<img>** tag is specifically not
whitelisted in the [Sanitizer](Manual:Sanitizer.php "wikilink"), nor is
the **`background-image`** CSS attribute.

However, there are several workarounds for those that require them.

## Vanilla install

If you only have sysop access to the Wiki, these are your best options.

### Site CSS

The most simplistic method, if your requirements for external images are
specialized (that is, restricted to one page or one image), is to add a
CSS rule to your MediaWiki:Common.css (or other CSS files, such as
MediaWiki:Skinname.css or /skins/skinname/main.css, etc) giving child
links of a certain class of object a background image. This method also
has some security, as it requires editing the site-wide CSS files,
meaning only sysops have access to modify the image shown.

For example (red sections are parts to configure for each image):

In MediaWiki:Common.css:

`'''`<tt>`.imagelink_`<span style="color:red;">`somename`</span>` a {`
`  width:`<span style="color:red;">`100`</span>`px;`
`  height:`<span style="color:red;">`100`</span>`px;`
`  display:block;`
`  text-decoration:none;`
`  background-image: url("`<span style="color:red;">`http://fullurltoimage`</span>`") `
`}`</tt>`'''`

In your wikicode:

`'''`<tt>`<div class="imagelink_`<span style="color:red;">`somename`</span>`">[[<span_style="color:red;">Some_link`</span>`| ]]`

</div>

</tt>'''

This would give the link the background image specified, as well as the
width and height of the image (which you have to set manually). To find
the location of an uploaded file, go to the image description page and
click the image itself, and copy the image location in the address bar.

For example on [:Image:Wiki.png](:Image:Wiki.png "wikilink"), the image
location is
<http://upload.wikimedia.org/wikipedia/mediawiki/b/bc/Wiki.png>
(location format will differ depending on local settings), and the width
and height would be set to 135px and 135px. So to make a link to the
main page here using that logo, one would add to
[MediaWiki:Common.css](MediaWiki:Common.css "wikilink"):

    .imagelink_wikilogo a {
      width:135px;
      height:135px;
      display:block;
      text-decoration:none;
      background-image: url("http://upload.wikimedia.org/wikipedia/mediawiki/b/bc/Wiki.png")
    }

And then use the wikicode:

    <div class="imagelink_wikilogo">[[MediaWiki|&nbsp;]]</div>

Which would give you:

<div class="imagelink_wikilogo">

[ ](MediaWiki "wikilink")

</div>

You can also use a thumbnail of an image, but make sure the thumbnail is
being used elsewhere, as most installations are not configured to
generate thumbnails on demand.

### Inline CSS

You can also attempt to superimpose an invisible link over an image via
CSS, such as is done in [Template:Click](Template:Click "wikilink"). An
example of a typical click template is:

    <div style="position: relative; width: {{{width}}}; height: {{{height}}}; overflow: hidden;">
    <div style="position: absolute; top: 0px; left: 0px; font-size: 100px; overflow: hidden; line-height: 100px; z-index: 3;">[[{{{link}}}|&nbsp;&nbsp;&nbsp;]]</div>
    <div style="position: absolute; top: 0px; left: 0px; z-index: 2;">[[Image:{{{image}}}|{{{width}}}]]</div>
    </div>

Known problems: It doesn't work in text-only browsers, and in screen
readers for the disabled, and possibly other situations. The technique
of using [CSS](w:CSS "wikilink") to change page content also completely
breaks an article's [web accessibility](w:web_accessibility "wikilink")
by contravening a [WAI](w:WAI "wikilink") priority-one
checkpoint.[1](http://www.w3.org/TR/WAI-WEBCONTENT/#tech-order-style-sheets)

### Redirect

A less elegant trick is to make the image description page a redirect to
the target. So for example [:Image:Wiki.png](:Image:Wiki.png "wikilink")
would be changed to content:

    #REDIRECT [[MediaWiki|MediaWiki]]

There are several disadvantages to this:

-   It doesn't always work, some installations/versions have
    internamespace redirects disabled.
-   The image appears at the top of the article. This is because
    MediaWiki redirects aren't really redirects, they simply bring the
    target page's data to the current URL, but on image description
    pages this is done after the image itself is shown.
-   It can only be done once per image.

## Native with configuration change

If you have server access, but do not want to install any extensions,
these solutions may work for you.

### External image syntax

If you enable
[$wgAllowExternalImages](Manual:$wgAllowExternalImages "wikilink")
(which allows external images from any domain) or
[$wgAllowExternalImagesFrom](Manual:$wgAllowExternalImagesFrom "wikilink")
(which restricts the list of domains), anyone can then easily create an
"external" link to an "external" image. External simply means: using the
full URL rather than a local link, so you can link locally, but you need
to use the full URL. The plainlinks class is used to remove the
"external link" icon:

<span class="plainlinks"><span style="color:red;">`http://linktopage http://linktoimage`</span></span>

So for example, were external images allowed here, you could link to the
[main page](MediaWiki "wikilink") with
<http://upload.wikimedia.org/wikipedia/mediawiki/b/bc/Wiki.png> using
wikicode like:

<span class="plainlinks">`[{{fullurl:MediaWiki}} http://upload.wikimedia.org/wikipedia/mediawiki/b/bc/Wiki.png]`</span>

This has the disadvantage of not registering the link, or the image use,
as well as not being easily portable to forks and mirrors.

### Raw HTML

If you enable [$wgRawHtml](Manual:$wgRawHtml "wikilink"), you can use
**<img>** tags freely, but this method is highly insecure.

There are, however, some extensions to make it safer, see
[Manual:$wgRawHtml\#Related_Extensions](Manual:$wgRawHtml#Related_Extensions "wikilink")
for details.

## via Extension

If you are willing to install an extension, several extensions have been
created to address this issue:

-   [Extension:ImageMap](Extension:ImageMap "wikilink") - advanced image
    shape-link extension, uses the html USEMAP features *(xml tag)*
-   [Extension:LinkedImage](Extension:LinkedImage "wikilink") - image
    links *(XML tag)*
-   [Extension:Icon](Extension:Icon "wikilink") - image links *(parser
    function)*

Or you can invent your own linked image syntax, by writing an extension
that registers it as a parser hook. See [Manual:Tag
extensions](Manual:Tag_extensions "wikilink") for information on
extending MediaWiki syntax.

## Other options

If you want, you can do some more drastic things, such as modify
/includes/Sanitizer.php (where the HTML tag whitelist is), and add
<img /> to the list of allowed tags.

## See also

-   [Help:Contents](Help:Contents "wikilink")
-   [Help:Links](Help:Links "wikilink")
-   [Help:Images](Help:Images "wikilink")

[Linked images](Category:Help "wikilink")