This page explains the image syntax when editing the wiki. Before using
images, you must and [upload a file](Help:Managing_files "wikilink").

__TOC__

<table>
<tbody>
<tr class="odd">
<td><p>|<strong>Description</strong></p></td>
<td><p>|<strong>You type</strong></p></td>
<td><p>|<strong>You get</strong></p></td>
</tr>
<tr class="even">
<td><p>Embed image<br />
(with alt text)</p></td>
<td><p><code>[[Image:Example.jpg|Sunflowers]]</code></p></td>
<td><figure>
<img src="Example.jpg" title="Sunflowers" alt="Sunflowers" /><figcaption aria-hidden="true">Sunflowers</figcaption>
</figure></td>
</tr>
<tr class="odd">
<td><p>Link to description page</p></td>
<td><p><code>[[:Image:Example.jpg|:Image:Example.jpg]]</code><br />
<code>[[:Image:Example.jpg|Sunflowers]]</code></p></td>
<td><p><a href=":Image:Example.jpg" title="wikilink">:Image:Example.jpg</a><br />
<a href=":Image:Example.jpg" title="wikilink">Sunflowers</a></p></td>
</tr>
<tr class="even">
<td><p>Link directly to file</p></td>
<td><p><code>[[Media:Example.jpg|Media:Example.jpg]]</code><br />
<code>[[Media:Example.jpg|Sunflowers]]</code></p></td>
<td><p><a href="Media:Example.jpg" title="wikilink">Media:Example.jpg</a><br />
<a href="Media:Example.jpg" title="wikilink">Sunflowers</a></p></td>
</tr>
<tr class="odd">
<td><p>Thumbnail<br />
(centered, 100 pixels<br />
wide, with caption)</p></td>
<td><p><code>[[Image:Example.jpg|center]]</code></p></td>
<td><figure>
<img src="Example.jpg" title="Example.jpg" alt="Example.jpg" /><figcaption aria-hidden="true">Example.jpg</figcaption>
</figure></td>
</tr>
<tr class="even">
<td><p>Border<br />
(100 pixels)<br />
Results in a very small gray border</p></td>
<td><p><code>[[Image:Wiki.png|border]]</code></p></td>
<td><figure>
<img src="Wiki.png" title="Wiki.png" alt="Wiki.png" /><figcaption aria-hidden="true">Wiki.png</figcaption>
</figure></td>
</tr>
<tr class="odd">
<td><p>Frameless<br />
Like thumbnail, respect user preferences for image width but without border and no right float.</p></td>
<td><p><code>[[Image:Example.jpg|frameless]]</code></p></td>
<td><figure>
<img src="Example.jpg" title="Example.jpg" alt="Example.jpg" /><figcaption aria-hidden="true">Example.jpg</figcaption>
</figure></td>
</tr>
</tbody>
</table>

## Syntax

The full syntax for displaying an image is:

`[[Image:{name}|{options}]]`

Where options can be zero or more of the following, separated by pipes:

-   `thumb`, `thumbnail`, or `frame`: Controls how the image is
    formatted
-   `left`, `right`, `center`, `none`: Controls the alignment of the
    image on the page
-   `{width}px`: Resizes the image to the given width in pixels
-   `{caption text}`
-   Special cases:
    -   `page=1`: displays the specified page when showing a djvu file.

The options can be given in any order. If a given option does not match
any of the other possibilities, it is assumed to be the caption text.
Caption text can contain wiki links or other formatting.

## Other files

You can link to an external file using the same syntax used for linking
to an external web page.

-   `[http://url.for/some/image.png]`

Or with different text:

-   `[http://url.for/some/image.png link text here]`

If it is enabled on your wiki (see
[Manual:$wgAllowExternalImages](Manual:$wgAllowExternalImages "wikilink")),
you can also embed external images. To do that, simply insert the
image's url:

-   `http://url.for/some/image.png`

## Gallery of images

It's easy to make a gallery of thumbnails with the `<gallery>` tag. The
syntax is:

    <gallery>
    Image:{filename}|{caption}
    Image:{filename}|{caption}
    {...}
    </gallery>

Captions are optional, and may contain wiki links or other formatting.

for example:

    <gallery>
    Image:Example.jpg|Item 1
    Image:Example.jpg|a link to [[Help:Contents|Help:Contents]]
    Image:Example.jpg
    Image:Example.jpg
    Image:Example.jpg|''italic caption''
    </gallery>

is formatted as:

Image:Example.jpg\|Item 1 Image:Example.jpg\|a link to
[Help:Contents](Help:Contents "wikilink") Image:Example.jpg
Image:Example.jpg Image:Example.jpg\|*italic caption*

## Administration of images/files

See: [Manual:Image
Administration](Manual:Image_Administration "wikilink")

## See also

-   [Linked images](Help:Linked_images "wikilink")
-   [Making images
    non-clickable](Manual:Non-clickable_Images "wikilink")

## External Links

-

-   <http://en.wikipedia.org/wiki/Wikipedia:Extended_image_syntax>

[Images](Category:Help "wikilink")