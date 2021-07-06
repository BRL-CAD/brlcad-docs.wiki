# labelface

__TOC__

## Syntax


labelface <Objects>

## Argument(s)


**<Objects>**


List of Valid BRL-CAD Solids

## Return Value(s)


No Return Values for this command.

## Description

The "labelface" command labels the faces of the indicated objects with
their index values in the MGED display window. The objects must have
already been displayed using [e](MGED_CMD_e_lower "wikilink"),
[E](MGED_CMD_E_upper "wikilink"), [ev](MGED_CMD_ev "wikilink"),
[B](MGED_CMD_B "wikilink"), or any other command that results in the
display of an object.

## Example(s)


**mged&gt;** labelface shapeb


Place index values in display near the center of the face

## See Also


[E](MGED_CMD_E_upper "wikilink")

[e](MGED_CMD_e_lower "wikilink")

[ev](MGED_CMD_ev "wikilink")

[B](MGED_CMD_B "wikilink")

[labelvert](MGED_CMD_labelvert "wikilink")

------------------------------------------------------------------------

[Labelface](Category:MGED "wikilink")