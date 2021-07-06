Tables may be authored in wiki pages using either HTML table elements
directly, or using wikicode formatting to define the table. HTML table
elements and their use are well described on various web pages and will
not be discussed here. The benefit of wikicode is that the table is
constructed of character symbols which tend to make it easier to
perceive the table structure in the article editing view compared to
HTML table elements.

A good general rule of thumb is to avoid using a table unless you need
to. Table markup often complicates page editing.

## Wiki table markup summary

|     |                                                                                                                             |
|-----|-----------------------------------------------------------------------------------------------------------------------------|
| {\| | start **table**                                                                                                             |
| \|+ | table **caption,** *optional;* only one per table and between table start and first row                                     |
| \|- | **table row,** *optional on first row* -- wiki engine assumes the first row                                                 |
| !   | **table header** cell, *optional.* Consecutive table headers may be added on same line separated by double marks (          |
| \|  | **table data** cell, *required!* Consecutive table data cells may be added on same line separated by double marks (<nowiki> |
| \|} | end **table**                                                                                                               |

-   The above marks must **start on a new line** except the double \|\|
    and !! for optionally adding consecutive cells to a line.
-   **XHTML attributes.** Each mark, except table end, optionally
    accepts one or more XHTML attributes. Attributes must be on the same
    line as the mark. Separate attributes from each other with a single
    space.
    -   Cells and caption (\| or \|\|, ! or !!, and \|+) hold content.
        So separate any attributes from content with a single pipe (\|).
        Cell content may follow on same line or on following lines.
    -   Table and row marks ({\| and \|-) do not directly hold content.
        Do *not* add pipe (\|) after their optional attributes. If you
        erroneously add a pipe after attributes for the table mark or
        row mark the parser will delete it *and* your final attribute if
        it was touching the erroneous pipe!
-   **Content** may (a) follow its cell mark on the same line after any
    optional XHTML attributes or (b) on lines below the cell mark.
    Content that uses wiki markup that itself needs to start on a new
    line, such as lists, headers, or nested tables, must of course be on
    its own new line.

## Simple table

### Plain

The following table lacks borders and good spacing but shows the
simplest wiki markup table structure

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{|
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

### Alternative

For more table-ish looking wiki markup cells can be listed on one line
separated by \|\|. This does not scale well for longer cell content such
as paragraphs. It works well for short bits of content however, such as
our example table.

Extra spaces within cells in the wiki markup can be added, as I have
done in the wiki markup below, to make the wiki markup itself look
better but they do not affect the actual table rendering.

HTML attributes can be added to tables on this page but have been left
out of the following example for simplicity.

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
<td><p>more</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
<td><p>more</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
<td><p>and more</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{|
|  Orange    ||   Apple   ||   more
|-
|   Bread    ||   Pie     ||   more
|-
|   Butter   || Ice cream ||  and more
|}</code></pre></td>
</tr>
</tbody>
</table>

### With HTML attributes

You can add HTML attributes to make your table look better
====border="1"====

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot;
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

====align="center" border="1"====

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| align=&quot;center&quot; border=&quot;1&quot;
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

#### Attributes on cells

You can put attributes on individual **cells.** Numbers for example may
look better aligned right

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
<td style="text-align: right;"><p>12,333.00</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
<td style="text-align: right;"><p>500.00</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
<td style="text-align: right;"><p>1.00</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot;
|Orange
|Apple
|align=&quot;right&quot;|12,333.00
|-
|Bread
|Pie
|align=&quot;right&quot;|500.00
|-
|Butter
|Ice cream
|align=&quot;right&quot;|1.00
|}</code></pre></td>
</tr>
</tbody>
</table>

#### Attributes on rows

You can put attributes on individual **rows,** too.

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
<td style="text-align: right;"><p>12,333.00</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
<td style="text-align: right;"><p>500.00</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
<td style="text-align: right;"><p>1.00</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot;
|Orange
|Apple
|align=&quot;right&quot;|12,333.00
|-
|Bread
|Pie
|align=&quot;right&quot;|500.00
|- style=&quot;font-style:italic;color:green;&quot;
|Butter
|Ice cream
|align=&quot;right&quot;|1.00
|}</code></pre></td>
</tr>
</tbody>
</table>

====cellspacing="0" border="1"====

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| cellspacing=&quot;0&quot; border=&quot;1&quot;
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

====cellpadding="20" cellspacing="0" border="1"====

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| cellpadding=&quot;20&quot; cellspacing=&quot;0&quot; border=&quot;1&quot;
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

*Note: This cellpadding example is not currently working properly on
mediawiki.org It is supposed to look like
[this](http://test.wikipedia.org/wiki/Table_test)*

### With HTML attributes and CSS styles

CSS style attributes can be added with or without other HTML attributes
====style="color:green;background-color:\#ffffcc;" cellpadding="20"
cellspacing="0" border="1"====

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| style=&quot;color:green;background-color:#ffffcc;&quot; cellpadding=&quot;20&quot; cellspacing=&quot;0&quot; border=&quot;1&quot;
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

## Table with TH headings

TH (HTML table headings) can be created by using ! instead of \|.
Headings usually show up bold and centered by default.

### Top headings

#### Each column

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<thead>
<tr class="header">
<th><p>Yummy</p></th>
<th><p>Yummier</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot; cellpadding=&quot;20&quot; cellspacing=&quot;0&quot;
!Yummy
!Yummier
|-
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

====Colspan="2"====

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<thead>
<tr class="header">
<th><p>Yummies</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot; cellpadding=&quot;20&quot; cellspacing=&quot;0&quot;
! colspan=&quot;2&quot;|Yummies
|-
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

### Side headings

#### Default

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<thead>
<tr class="header">
<th><p>Fruit</p></th>
<th><p>Orange</p></th>
<th><p>Apple</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>Dish</p></td>
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="even">
<td><p>Complement</p></td>
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot; cellpadding=&quot;20&quot; cellspacing=&quot;0&quot;
!Fruit
|Orange
|Apple
|-
!Dish
|Bread
|Pie
|-
!Complement
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

#### Right justify

Right justified side headings can be done as follows

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<thead>
<tr class="header">
<th style="text-align: right;"><p>Fruit</p></th>
<th><p>Orange</p></th>
<th><p>Apple</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: right;"><p>Dish</p></td>
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="even">
<td style="text-align: right;"><p>Complement</p></td>
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot; cellpadding=&quot;20&quot; cellspacing=&quot;0&quot;
!align=&quot;right&quot; |Fruit
|Orange
|Apple
|-
!align=&quot;right&quot; |Dish
|Bread
|Pie
|-
!align=&quot;right&quot; |Complement
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

## Caption

A **table caption** can be added to the top of any table as follows

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<caption>Food complements</caption>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot; cellpadding=&quot;20&quot; cellspacing=&quot;0&quot;
|+Food complements
|-
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

**Attributes** can be added to the caption as follows

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<caption>align="bottom" style="color:#e76700;"|<em>Food complements</em></caption>
<tbody>
<tr class="odd">
<td><p>Orange</p></td>
<td><p>Apple</p></td>
</tr>
<tr class="even">
<td><p>Bread</p></td>
<td><p>Pie</p></td>
</tr>
<tr class="odd">
<td><p>Butter</p></td>
<td><p>Ice cream</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;1&quot; cellpadding=&quot;20&quot; cellspacing=&quot;0&quot;
|+align=&quot;bottom&quot; style=&quot;color:#e76700;&quot;|&#39;&#39;Food complements&#39;&#39;
|-
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

## Table with H1, H2, H3 etc. headings

HTML H1, H2, H3, H4 etc. headings can be created the standard wiki
markup way with ==equal== signs and **must be on a line all by
themselves** to work.

**Preview the whole table.** If you click on an edit tab for a heading
*within* a table, edit, and preview, the parent table will display
erroneously broken because part of it will be missing.

Keep the heading hierarchy consistent with the rest of the page so that
the table of contents at page top works correctly.

<table style="width:10%;">
<colgroup>
<col style="width: 5%" />
<col style="width: 5%" />
</colgroup>
<tbody>
<tr class="odd">
<td><table>
<tbody>
<tr class="odd">
<td><h3 id="yummiest_1">Yummiest</h3></td>
</tr>
<tr class="even">
<td><p>Orange</p></td>
</tr>
<tr class="odd">
<td><p>Bread</p></td>
</tr>
<tr class="even">
<td><p>Butter</p></td>
</tr>
</tbody>
</table></td>
<td><pre><code>{| border=&quot;3&quot;  cellpadding=&quot;20&quot; cellspacing=&quot;0&quot;
|colspan=&quot;2&quot;|
===Yummiest===
|-
|Orange
|Apple
|-
|Bread
|Pie
|-
|Butter
|Ice cream
|}</code></pre></td>
</tr>
</tbody>
</table>

## Caveat

### Negative numbers

Negative value minus sign can break your table (it may display missing
some values) if you start a cell on a new line with a negative number or
a parameter that evaluates to a negative number (\|-6) because that is
the wiki markup for table row, not table cell. To avoid this, insert a
space before the value (\| -6) or use in-line cell markup (\|\|-6).

## External links

[Tables](Category:Help "wikilink")
[Category:Tables](Category:Tables "wikilink")