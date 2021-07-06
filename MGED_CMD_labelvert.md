# labelvert

__TOC__

## Syntax


labelvert <Objects>

## Argument(s)


**<Objects>**


List of Valid BRL-CAD Solids

## Proposed Argument(s)


**-c**


Optional. This is the default argument which selects coordinate labels.

<!-- -->


**-i**


Selects index label for the vertices.

## Return Value(s)


No Return Values for this command.

## Description

The "labelvert" command labels the vertices of the indicated objects
with their coordinate values in the MGED display window. The objects
must have already been displayed using [e](MGED_CMD_e_lower "wikilink"),
[E](MGED_CMD_E_upper "wikilink"), [ev](MGED_CMD_ev "wikilink"),
[B](MGED_CMD_B "wikilink"), or any other command that results in the
display of an object.

## Example(s)


**mged&gt;** labelvert shapeb


Place coordinate values in display near the vertices of shapeb

## See Also


[E](MGED_CMD_E_upper "wikilink")

[e](MGED_CMD_e_lower "wikilink")

[ev](MGED_CMD_ev "wikilink")

[B](MGED_CMD_B "wikilink")

[labelface](MGED_CMD_labelface "wikilink")

[Labelvert](Category:MGED "wikilink")