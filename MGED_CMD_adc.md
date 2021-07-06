# adc

__TOC__

## Syntax


adc \[-i\] \[subcommand\]

## Argument(s)


**-i**


Supplied value(s) will be treated as increments

<!-- -->


**vars**


Returns a list of all ADC variables and their values (i.e., var = val).

<!-- -->


**draw**


\[<I>0\|1</I>\] Set or get the draw parameter.

<!-- -->


**a1**


\[<I>angle</I>\] Set or get angle1 in degrees.

<!-- -->


**a2**


\[<I>angle</I>\] Set or get angle2 in degrees.

<!-- -->


**dst**


\[<I>distance</I>\]Set or get radius (distance) of tick in local units.

<!-- -->


**odst**


\[<I>distance</I>\] Set or get radius (distance) of tick (+-2047).

<!-- -->


**hv**


\[<I>position</I>\] Set or get position (grid coordinates and local
units).

<!-- -->


**xyz**


\[<I>position</I>\] Set or get position (model coordinates and local
units).

<!-- -->


**x**


\[<I>xpos</I>\] Set or get horizontal position (+-2047).

<!-- -->


**y**


\[<I>xpos</I>\] Set or get vertical position (+-2047).

<!-- -->


**dh**


<I>distance</I> Add to horizontal position (grid coordinates and local
units).

<!-- -->


**dv**


<I>distance</I> Add to vertical position (grid coordinates and local
units).

<!-- -->


**dx**


<I>distance</I> Add to <I>x</I> position (model coordinates and local
units).

<!-- -->


**dy**


<I>distance</I> Add to <I>y</I> position (model coordinates and local
units).

<!-- -->


**dz**


<I>distance</I> Add to <I>z</I> position (model coordinates and local
units).

<!-- -->


**anchor_pos**


\[<I>0\|1</I>\] Anchor ADC to current position in model coordinates.

<!-- -->


**anchor_a1**


\[<I>0\|1</I>\] Anchor angle1 to go through anchorpoint_a1.

<!-- -->


**anchor_a2**


\[<I>0\|1</I>\] Anchor angle2 to go through anchorpoint_a2.

<!-- -->


**anchor_dst**


\[<I>0\|1</I>\] Anchor tick distance to go through anchorpoint_dst.

<!-- -->


**anchorpoint_a1**


\[<I>x y z</I>\] Set or get anchor point for angle1 (model coordinates
and local units).

<!-- -->


**anchorpoint_a2**


\[<I>x y z</I>\] Set or get anchor point for angle2 (model coordinates
and local units).

<!-- -->


**anchorpoint_dst**


\[<I>x y z</I>\] Set or get anchor point for tick distance (model
coordinates and local units).

<!-- -->


**reset**


Reset all values to their defaults.

<!-- -->


**help**


Print the help message.

## Return Value(s)


**vars**


Returns a list of all ADC variables and their values (i.e., var = val).

<!-- -->


**draw**


\[<I>0\|1</I>\] Set or get the draw parameter.

<!-- -->


**a1**


\[<I>angle</I>\] Set or get angle1 in degrees.

<!-- -->


**a2**


\[<I>angle</I>\] Set or get angle2 in degrees.

<!-- -->


**dst**


\[<I>distance</I>\]Set or get radius (distance) of tick in local units.

<!-- -->


**odst**


\[<I>distance</I>\] Set or get radius (distance) of tick (+-2047).

<!-- -->


**hv**


\[<I>position</I>\] Set or get position (grid coordinates and local
units).

<!-- -->


**xyz**


\[<I>position</I>\] Set or get position (model coordinates and local
units).

<!-- -->


**x**


\[<I>xpos</I>\] Set or get horizontal position (+-2047).

<!-- -->


**y**


\[<I>xpos</I>\] Set or get vertical position (+-2047).

<!-- -->


**dh**


<I>distance</I> Add to horizontal position (grid coordinates and local
units).

<!-- -->


**dv**


<I>distance</I> Add to vertical position (grid coordinates and local
units).

<!-- -->


**dx**


<I>distance</I> Add to <I>x</I> position (model coordinates and local
units).

<!-- -->


**dy**


<I>distance</I> Add to <I>y</I> position (model coordinates and local
units).

<!-- -->


**dz**


<I>distance</I> Add to <I>z</I> position (model coordinates and local
units).

<!-- -->


**anchorpoint_a1**


\[<I>x y z</I>\] Set or get anchor point for angle1 (model coordinates
and local units).

<!-- -->


**anchorpoint_a2**


\[<I>x y z</I>\] Set or get anchor point for angle2 (model coordinates
and local units).

<!-- -->


**anchorpoint_dst**


\[<I>x y z</I>\] Set or get anchor point for tick distance (model
coordinates and local units).

<!-- -->


**reset**


Reset all values to their defaults.

<!-- -->


**help**


Print the help message.

## Description

This command controls the angle/distance cursor. The <I>adc</I> command
with no arguments toggles the display of the angle/distance cursor
(ADC). Note that the <I>-i</I> option is ignored when getting values or
when used with subcommands where this option makes no sense. You can
also control the position, angles, and radius of the ADC using a knob or
the [knob](MGED_CMD_knob "wikilink") command.

## Example(s)


**mged&gt;** adc


Toggle display of the angle/distance cursor

<!-- -->


**mged&gt;** adc a1 37.5


Set angle1 to 37.5˚

<!-- -->


'''mged&gt;

<FONT COLOR="#FF0000">37.5 </FONT>''' adc a1



Gets angle1.

<!-- -->


**mged&gt;** adc xyz 100 0 0


Move ADC position to (100, 0, 0), model coordinates and local units.

## See Also


No related commands.

------------------------------------------------------------------------

Page Generated by David Loman on: 10/11/2007 at: 9:18:54 AM

[Adc](Category:MGED "wikilink")
[Adc](Category:MGED_view_manipulation "wikilink")