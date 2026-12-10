# GridFlock

A gridfinity-compatible baseplate generator for small printer beds. Cuts the base plate into pieces that fit the printer bed and can be linked together using puzzle-style locking connectors. 

<div align="center">
  <a href="https://gridflock.yawk.at/?utm_source=github&utm_campaign=readme_gridflock_banner"><img src="docs/banner-generator-yawkat.png" width="48%" alt="Official Generator: Advanced Features"></a>
  <a href="https://gridfinity.perplexinglabs.com/pr/gridflock/0/0"><img src="docs/banner-generator-perplexinglabs.png" width="48%" alt="Perplexinglabs Generator"></a>
</div>

An online generator for the latest version version of GridFlock is available [here](https://gridflock.yawk.at/?utm_source=github&utm_campaign=readme_gridflock). You can also use [the perplexinglabs generator](https://gridfinity.perplexinglabs.com/pr/gridflock/0/0) which is a bit more stable. Please also support the model page [on Printables](https://www.printables.com/model/1579487-gridflock-gridfinity-baseplate-generator).

Similar projects include GridPlates (DMCA'd) and GRIPS, but GridFlock is an independent, open-source, clean-room implementation. My goal is truly open community development. If you are missing a feature that is available in GridPlates or GRIPS, please create a GitHub ticket.

GridFlock uses [Gridfinity Rebuilt](https://github.com/kennetek/gridfinity-rebuilt-openscad) (under MIT license) for the baseplate cutter.

For inserting magnets, check out [the jig](#jig).

<!-- openscad -o docs/images/whole.png --camera=0,-10,0,40,0,10,900 -D plate_size='[420, 420]' -->
<img src="docs/images/whole.png" alt="Whole plate" />

<!-- openscad -o docs/images/closeup.png --camera=0,30,0,40,0,25,300 -D plate_size='[420, 420]' -->
<img src="docs/images/closeup.png" alt="Closeup" />

- [GridFlock](#gridflock)
  - [Connectors](#connectors)
    - [Intersection Puzzle](#intersection-puzzle)
      - [Connector Fit](#connector-fit)
    - [Edge Puzzle](#edge-puzzle)
      - [Connector Height](#connector-height)
      - [Connector Count](#connector-count)
  - [Magnets](#magnets)
    - [No Magnets](#no-magnets)
    - [Press-Fit magnets](#press-fit-magnets)
      - [Jig](#jig)
    - [Release slot](#release-slot)
    - [Glued magnets](#glued-magnets)
    - [Rounded corner frame](#rounded-corner-frame)
      - [Magnet border](#magnet-border)
    - [Solid frame](#solid-frame)
  - [Click Latch](#click-latch)
    - [ClickGroove](#clickgroove)
      - [Special Bins](#special-bins)
      - [Gap Length](#gap-length)
      - [Tab Length](#tab-length)
      - [Depth](#depth)
      - [Latch Strength](#latch-strength)
      - [Latch Wall Strength](#latch-wall-strength)
    - [Arc Style Latch](#arc-style-latch)
      - [Length](#length)
      - [Distance](#distance)
      - [Latch Strength](#latch-strength-1)
      - [Latch Wall Strength](#latch-wall-strength-1)
      - [Height](#height)
      - [Steepness](#steepness)
  - [Filler](#filler)
    - [None](#none)
    - [Integer Fraction](#integer-fraction)
    - [Dynamic](#dynamic)
  - [Lightweight](#lightweight)
    - [Click latch](#click-latch-1)
    - [Wall thickness](#wall-thickness)
    - [Connector fill](#connector-fill)
    - [Open frame border](#open-frame-border)
    - [Bottom lip](#bottom-lip)
  - [Corner radius](#corner-radius)
  - [Alignment](#alignment)
  - [Custom cell size](#custom-cell-size)
  - [Solid base](#solid-base)
  - [Bottom Chamfer](#bottom-chamfer)
  - [Top Chamfer](#top-chamfer)
  - [Numbering](#numbering)
    - [Squeezed number](#squeezed-number)
  - [Plate Wall](#plate-wall)
    - [Top plate wall](#top-plate-wall)
    - [Bottom plate wall](#bottom-plate-wall)
    - [Variable wall height](#variable-wall-height)
  - [openGrid Adapter](#opengrid-adapter)
    - [Adapter types](#adapter-types)
      - [Standard openGrid](#standard-opengrid)
      - [openConnect](#openconnect)
  - [Intersection Holes](#intersection-holes)
    - [Screw dimensions](#screw-dimensions)
    - [Intersection magnets](#intersection-magnets)
      - [Magnet dimensions](#magnet-dimensions)
      - [Press-fit pocket](#press-fit-pocket)
      - [Magnet chamfer](#magnet-chamfer)
      - [Magnet floor](#magnet-floor)
      - [Magnet release hole](#magnet-release-hole)
    - [Hole locations](#hole-locations)
      - [Plate corners](#plate-corners)
      - [Plate edges](#plate-edges)
      - [Segment corners](#segment-corners)
      - [Segment edges](#segment-edges)
      - [Other intersections](#other-intersections)
      - [Combined](#combined)
  - [Horizontal Screws](#horizontal-screws)
  - [Thumb Screw](#thumb-screw)
  - [Segmentation](#segmentation)
    - [Horizontal](#horizontal)
    - [Vertical](#vertical)
    - [Separate edge padding](#separate-edge-padding)
  - [Edge Adjustment](#edge-adjustment)
    - [Shifting the grid](#shifting-the-grid)
    - [Adding empty space](#adding-empty-space)
    - [Squeezing in extra cells](#squeezing-in-extra-cells)
  - [Top Slice](#top-slice)
  - [Stacked Print](#stacked-print)
    - [Segment Gap](#segment-gap)
    - [Duplicates](#duplicates)
    - [Flipping](#flipping)
    - [Top Slice](#top-slice-1)
  - [Cell override](#cell-override)
    - [Normal cell](#normal-cell)
    - [Solid](#solid)
    - [Empty](#empty)
    - [Irregular Shapes](#irregular-shapes)
  - [Building from source](#building-from-source)
  - [Why the name?](#why-the-name)

## Connectors

When the plate size exceeds your printer's bed size, GridFlock will split the plate into multiple pieces called 'segments'. To connect these segments, multiple connector designs are available.

### Intersection Puzzle

[Interactive example](https://gridflock.yawk.at/?utm_source=github&utm_campaign=readme_gridflock_example#eyJiZWRfc2l6ZSI6WzUwLDUwXSwicGxhdGVfc2l6ZSI6Wzg0LDg0XX0%3D)

This mode adds small puzzle-style connectors at cell intersections. This is similar to GridPlates and GRIPS, and relatively easy to print. However, in my experience, these connectors can sometimes lead to gaps between the segments. The shape of these connectors is fixed in [puzzle.svg](https://github.com/yawkat/GridFlock/blob/main/puzzle.svg) and cannot be customized without editing the SVG.

<!-- openscad -o docs/images/intersection-puzzle.png --camera=0,30,0,40,0,25,300 -D plate_size='[420, 420]' -->
<img src="docs/images/intersection-puzzle.png" alt="Intersection puzzle" />

#### Connector Fit

The intersection puzzle connector is intentionally tight to produce a secure fit. It may be necessary to use a mallet or hammer to connect plates.

If the puzzle connector is too tight for your print settings, you can use the `intersection_puzzle_fit` parameter to produce a looser fit. A value of 0 produces the loosest fit, while 1 is the tightest. Try multiple settings and see which works best for you. Tight fit example (`intersection_puzzle_fit=1`):

<!-- openscad -o docs/images/intersection-puzzle-tight.png --camera=0,0,0,40,0,25,70 -D plate_size='[84, 84]' -D bed_size='[50, 1000]' -D magnets=false -->
<img src="docs/images/intersection-puzzle-tight.png" alt="Intersection puzzle (tight)" />

Loose fit example (`intersection_puzzle_fit=0`):

<!-- openscad -o docs/images/intersection-puzzle-loose.png --camera=0,0,0,40,0,25,70 -D plate_size='[84, 84]' -D bed_size='[50, 1000]' -D magnets=false -D intersection_puzzle_fit=0 -->
<img src="docs/images/intersection-puzzle-loose.png" alt="Intersection puzzle (loose)" />

You can find small grids with different fit values to calibrate [on printables](https://www.printables.com/model/1579487-gridflock-gridfinity-baseplate-generator/files).

### Edge Puzzle

[Interactive example](https://gridflock.yawk.at/?utm_source=github&utm_campaign=readme_gridflock_example#eyJiZWRfc2l6ZSI6WzUwLDUwXSwicGxhdGVfc2l6ZSI6Wzg0LDg0XSwiY29ubmVjdG9yX2ludGVyc2VjdGlvbl9wdXp6bGUiOmZhbHNlLCJjb25uZWN0b3JfZWRnZV9wdXp6bGUiOnRydWV9)

The edge puzzle mode uses larger connectors placed at the edges of cells, instead of intersections. This leads to a more accurate fit, but is a bit harder to print, and uses more filament.

This connector is a good alternative to the intersection puzzle if the plate has enough vertical height. Try both and see what works best for you. You can also technically enable both at the same time, though I don't know why you would.

* The connector does not use the full height, so that a segment corner with female connectors on both sides isn't cut off from the rest of the segment (see [Connector Height](#connector-height)). The male connector also has a cutout matching the bin in the neighbouring cell. Without magnets, this leaves the connector only about 2mm tall.
* With a [click latch](#click-latch) and nothing under the latch (no magnets, `solid_base=0`), cells have no latch on edges with an edge puzzle connector. The latch's relief gap would otherwise run right behind the male connector from the bed to the top, so the connector would hang on the thin wall in front of the gap.
* To make the female connectors more sturdy and easier to print, an extra "bar" is added at the magnet level, on those edges where a female connector is placed (only if magnets are enabled). You can see it in the screenshot. With this bar, it may be viable to make the connector full-height and avoid the overhang.
* Unlike the intersection mode, the edge puzzle connectors are highly customizable for your circumstances.

<!-- openscad -o docs/images/edge-puzzle.png --camera=0,30,0,40,0,25,300 -D plate_size='[420, 420]' -D connector_intersection_puzzle=false -D connector_edge_puzzle=true -D magnets=true -->
<img src="docs/images/edge-puzzle.png" alt="Edge puzzle" />

<!-- regression tests: -->
<!-- openscad -o docs/images/edge-puzzle-clickgroove.png --camera=0,0,0,10,0,10,400 -D plate_size='[168, 168]' -D bed_size='[100,100]' -D connector_intersection_puzzle=false -D connector_edge_puzzle=true -D click=true -D click_style=1 -->

#### Connector Height

The edge puzzle connector height can be configured using the `edge_puzzle_height_female` property. The male connector is smaller than this option by `edge_puzzle_height_male_delta`.

With default settings, the male side of the connector can only be pushed into the female side from below. If you increase the `edge_puzzle_height_female` to e.g. 10mm, it will use the full height, and the connector can be pushed from both sides.

<!-- openscad -o docs/images/edge-puzzle-full-height.png --camera=0,0,0,40,0,10,200 -D plate_size='[84, 63]' -D connector_intersection_puzzle=false -D connector_edge_puzzle=true -D 'bed_size=[50, 80]' -D magnets=true -D edge_puzzle_height_female=10 -->
<img src="docs/images/edge-puzzle-full-height.png" alt="Edge puzzle connector with full height" />

The problem with the full-height connector is that it can lead to unconnected pieces if there is no magnet layer for support. You can see in the below example that the bottom left corner of the top right segment has no connection to the rest of the segment.

<!-- openscad -o docs/images/edge-puzzle-unconnected.png --camera=0,0,0,40,0,10,200 -D plate_size='[84, 84]' -D connector_intersection_puzzle=false -D connector_edge_puzzle=true -D 'bed_size=[50, 50]' -D magnets=false -D edge_puzzle_height_female=10 -->
<img src="docs/images/edge-puzzle-unconnected.png" alt="Edge puzzle connector with full height leading to unconnected part" />

#### Connector Count

The connector count can be configured using the `edge_puzzle_count` property.

<!-- openscad -o docs/images/edge-puzzle-multi.png --camera=0,0,0,40,0,10,200 -D plate_size='[84, 63]' -D connector_intersection_puzzle=false -D connector_edge_puzzle=true -D 'bed_size=[50, 80]' -D magnets=true -D edge_puzzle_count=3 -->
<img src="docs/images/edge-puzzle-multi.png" alt="Multiple edge puzzle connectors" />

## Magnets

GridFlock supports the standard Gridfinity magnet layout. Note that magnets require additional vertical room.

Magnets are assumed to be round. The exact size can be configured with the `magnet_diameter` and `magnet_height` options.

### No Magnets

It is possible to disable magnets altogether to save filament and vertical space.

<!-- openscad -o docs/images/magnets-none.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=false -->
<img src="docs/images/magnets-none.png" alt="No Magnets" />

### Press-Fit magnets

Press-fit magnets require no glue. The magnets are simply pressed into the pockets from the side. A jig for easily inserting magnets is available [on printables](https://www.printables.com/model/1579487-gridflock-gridfinity-baseplate-generator/files) (thanks @nelsonjchen!).

<!-- openscad -o docs/images/magnets-press-fit.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=true -->
<img src="docs/images/magnets-press-fit.png" alt="Press-fit magnets" />

The layers above and below the magnet can be configured using the `magnet_top` and `magnet_bottom` options. 

Because the distance to the bin magnets is larger, press-fit magnets make for a weaker connection than glue-in magnets.

#### Jig

GridFlock includes a magnet insertion jig that makes pressing in magnets easy and fast (thanks @nelsonjchen!). You can download the jig [on printables](https://www.printables.com/model/1579487-gridflock-gridfinity-baseplate-generator/files). There is also [a remix available](https://www.printables.com/model/1640587-gridflock-magnet-jig-tweaked) that improves the jig further. Note that the remix is not generated as part of GridFlock, so future geometry changes may not be included (see [issue](https://github.com/yawkat/GridFlock/issues/39)).

The jig prints in two pieces, a main frame and a pusher. The pusher needs to be printed with supports, and should have a high infill percentage.

<img src="docs/jig-images/parts.jpg" alt="Jig parts"/>

First, insert the reference magnet. The reference magnet will make sure that any magnets you put into the plate will have the right orientation, and it helps with pulling the magnets into place. Make sure it has the right orientation – see the below instructions on how the jig is used to figure it out. Place the reference magnet in the circled slot:

<img src="docs/jig-images/reference-magnet-circle.jpg" alt="The jig with a circle around the reference magnet slot"/>

Next, push the reference magnet into the jig until it is fully seated. Here you can see it halfway:

<img src="docs/jig-images/reference-magnet-half.jpg" alt="Reference magnet inserted half-way"/>

Now, place the jig on top of the pusher to finish assembly:

<img src="docs/jig-images/assembled.jpg" alt="Assembled jig"/>

Now that the jig is assembled, you can start using it to populate your baseplate. Load a stack of magnets into the jig, and then place the baseplate upside down on the jig:

<img src="docs/jig-images/placement-before.jpg" alt="Baseplate on top of the jig"/>

Now you can use the pusher to insert the magnet into the baseplate:

<img src="docs/jig-images/placement-after.jpg" alt="Baseplate on top of the jig with magnet pushed in"/>

Pull the pusher back into its original position to release the baseplate. You can now turn the jig by 90° to insert the next magnet, and then move the baseplate to fill the next square with magnets.

<!-- These images are generated for regression detection purposes. -->
<!-- openscad -o docs/images/jig-main.png --camera=0,0,0,40,0,10,200 -D part='"jig"' mag_insert_jig.scad -->
<!-- openscad -o docs/images/jig-pusher.png --camera=0,0,0,40,0,10,200 -D part='"pusher"' mag_insert_jig.scad -->
<!-- openscad -o docs/images/jig-main-below.png --camera=0,0,0,140,0,10,200 -D part='"jig"' mag_insert_jig.scad -->
<!-- openscad -o docs/images/jig-pusher-below.png --camera=0,0,0,140,0,10,200 -D part='"pusher"' mag_insert_jig.scad -->

### Release slot

On the bottom side of the plate there is a slot so you can push out any inserted magnet with a screwdriver.

<!-- openscad -o docs/images/magnets-press-fit-below.png --camera=0,0,0,140,0,10,200 -D plate_size='[105, 63]' -D magnets=true -->
<img src="docs/images/magnets-press-fit-below.png" alt="Press-fit magnets from below" />

The width of this slot can be adjusted with the `magnet_release_width` setting. Setting this to 0 disables the release slot.

For glue-in magnets, there is a hole instead of a slot. The diameter of the hole is also controlled by `magnet_release_width`.

### Glued magnets

Magnets can also be glued in from the top:

<!-- openscad -o docs/images/magnets-glue-in.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=true -D magnet_style=0 -->
<img src="docs/images/magnets-glue-in.png" alt="Glued magnets (top)" />

The `magnet_bottom` option is identical to the press-fit version, but the `magnet_top` option is ignored.

Or they can be glued from the bottom:

<!-- openscad -o docs/images/magnets-glue-in-bottom.png --camera=0,0,0,140,0,10,200 -D plate_size='[105, 63]' -D magnets=true -D magnet_style=2 -->
<img src="docs/images/magnets-glue-in-bottom.png" alt="Glued magnets (bottom)" />

By tuning the magnet size, this last magnet style can also be used to press-fit magnets from the bottom, similar to Gridfinity Refined.

### Rounded corner frame

By default, the vertical space for the magnet is not fully filled in to save filament. This is called the "rounded corner" frame style.

<img src="docs/images/magnets-press-fit.png" alt="Press-fit magnets" />

#### Magnet border

To save filament, you can set a lower `magnet_border`:

<!-- openscad -o docs/images/magnet-border-1.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=true -D magnet_border=1 -D magnet_style=1 -->
<img src="docs/images/magnet-border-1.png" alt="Magnet border" />

### Solid frame

Using the `magnet_frame_style` option, you can change the magnet layer to be fully filled in.

> [!WARNING]
> The solid frame style cannot be combined with the press-fit magnet style because there is no way to push the magnets in.

<!-- openscad -o docs/images/magnets-solid.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=true -D magnet_style=0 -D magnet_frame_style=0 -->
<img src="docs/images/magnets-solid.png" alt="Solid magnet frame" />

## Click Latch

If you do not wish to use magnets, but still want a more secure fit for your bins, a click latch is an option. A click latch grips the bottom of the bin.

> [!WARNING]
> When a bin is placed on the baseplate, the click latch is under constant mechanical stress. This causes the plastic to deform over time ("creep"), reducing the grip strength. _PLA is very susceptible to this._ PETG is more resistant, but long-term tests are still scarce, so _consider this feature experimental_.

### ClickGroove

Like other click latch designs, a ClickGroove baseplate works with standard Gridfinity bins, with similar creep problems. When used with a ClickGroove bin, however, a special notch in the bin's base allows the baseplate to grab on _without stress_, which reduces long term creep.

<!-- openscad -o docs/images/click2.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D click=true -D click_style=1 -->
<img src="docs/images/click2.png" alt="ClickGroove baseplate" />

<!-- regression testing: -->
<!-- openscad -o docs/images/click2-bottom-chamfer-1.png --camera=0,0,0,140,0,10,200 -D plate_size='[86, 86]' -D click=true -D click_style=1 -D bottom_chamfer='[0,0,0,0]' -->
<!-- openscad -o docs/images/click2-bottom-chamfer-2.png --camera=0,0,0,140,0,10,200 -D plate_size='[86, 86]' -D click=true -D click_style=1 -D bottom_chamfer='[1,1,0,0]' -->
<!-- openscad -o docs/images/click2-bottom-chamfer-3.png --camera=0,0,0,140,0,10,200 -D plate_size='[86, 86]' -D click=true -D click_style=1 -D bottom_chamfer='[2,2,1,1]' -->
<!-- openscad -o docs/images/click2-bottom-chamfer-4.png --camera=0,0,0,140,0,10,200 -D plate_size='[86, 86]' -D click=true -D click_style=1 -D bottom_chamfer='[3,3,2,2]' -->

#### Special Bins

To avoid creep and take full advantage of the ClickGroove system, your bins need a compatible groove. There is a template bin with this groove [on printables](https://www.printables.com/model/1579487-gridflock-gridfinity-baseplate-generator/files). To add it to a bin, use the [Gridfinity Rebase tool](https://gridfinity.tools/rebase/). The tool can modify community-created bins, or those created with a generator like [Gridfinity Extended](https://docs.ostat.com/docs/openscad/gridfinity-extended).

<!-- openscad -o docs/images/click2-bin.png --camera=0,0,3,80,0,20,50 clickgroove-base.scad -->
<img src="docs/images/click2-bin.png" alt="ClickGroove bin template" />

#### Gap Length

The length of the gap behind the click latch can be configured with `clickgroove_gap_length`. A higher value will lead to less resistance when locking and unlocking.

<!-- openscad -o docs/images/click2-gap-length.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=1 -D clickgroove_gap_length=10 -->
<img src="docs/images/click2-gap-length.png" alt="Click latch with clickgroove_gap_length=10" />

#### Tab Length

The length of the tab that engages with the bin groove can be configured with `clickgroove_tab_length`.

<!-- openscad -o docs/images/click2-tab-length.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=1 -D clickgroove_tab_length=5 -->
<img src="docs/images/click2-tab-length.png" alt="Click latch with clickgroove_tab_length=5" />

#### Depth

The depth of the tab can be configured with `clickgroove_depth`. Changing this value has a big impact on latching strength, so be careful.

<!-- openscad -o docs/images/click2-depth.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=1 -D clickgroove_depth=2 -->
<img src="docs/images/click2-depth.png" alt="Click latch with clickgroove_depth=2" />

#### Latch Strength

The `clickgroove_strength` property controls the thickness of the latch itself. This is measured from the very bottom of the latch which, if you look at the gridfinity specification, has a chamfer of 0.7mm, so the strength needs to be higher than this to get any reasonable latch height. Here's an example with `clickgroove_strength=2.5` (and `clickgroove_wall_strength=0`, or else there would not be enough space):

<!-- openscad -o docs/images/click1-strength-2.5.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=1 -D clickgroove_strength=2.5 -D clickgroove_wall_strength=0 -->
<img src="docs/images/click1-strength-2.5.png" alt="Click latch with clickgroove_strength=2.5" />

#### Latch Wall Strength

The `clickgroove_wall_strength` property controls the thickness of the wall behind the latch. This wall serves two purposes: It adds rigidity to the baseplate, and it prevents the click latch from bending too far. Note that the wall is measured per cell, so if you have two neighbouring cells, the actual wall thickness will be double this value. An example with `clickgroove_wall_strength=2` (and reduced `clickgroove_strength`):

<!-- openscad -o docs/images/click1-wall-strength-2.png --camera=0,0,0,40,0,10,100 -D plate_size='[84, 42]' -D click=true -D click_style=1 -D clickgroove_strength=0.8 -D clickgroove_wall_strength=2 -->
<img src="docs/images/click1-wall-strength-2.png" alt="Click latch with clickgroove_wall_strength=2" />

### Arc Style Latch

The arc-style latch is a more traditional and robust design. However it is very susceptible to creep.

<!-- openscad -o docs/images/click1.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D click=true -D click_style=0 -->
<img src="docs/images/click1.png" alt="Click latch" />

There are various parameters you can use to tune the click latch mechanism.

#### Length

The latch is composed of two arcs at each end, and an optional middle straight section. The total length of the latch is configured using the `click1_outer_length` property:

<!-- openscad -o docs/images/click1-outer-length-20.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_outer_length=20 -->
<img src="docs/images/click1-outer-length-20.png" alt="Click latch with click1_outer_length=20" />

The length of the straight section is configured using `click1_inner_length`, which is 0 by default (no straight section). Here is an example with a 20mm straight section:

<!-- openscad -o docs/images/click1-inner-length-20.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_inner_length=20 -->
<img src="docs/images/click1-inner-length-20.png" alt="Click latch with click1_inner_length=20" />

#### Distance

The `click1_distance` property changes the distance that the latch protudes into the bin area. A larger distance can increase grip strength, but makes the bin more difficult to place into the baseplate. Zero distance:

<!-- openscad -o docs/images/click1-distance-0.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_distance=0 -->
<img src="docs/images/click1-distance-0.png" alt="Click latch with click1_distance=0" />

5mm distance (don't do this):

<!-- openscad -o docs/images/click1-distance-5.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_distance=5 -->
<img src="docs/images/click1-distance-5.png" alt="Click latch with click1_distance=5" />

#### Latch Strength

The `click1_strength` property controls the thickness of the latch itself. This is measured from the very bottom of the latch which, if you look at the gridfinity specification, has a chamfer of 0.7mm, so the strength needs to be higher than this to get any reasonable latch height. Here's an example with `click1_strength=2.5` (and `click1_wall_strength=0`, or else there would not be enough space):

<!-- openscad -o docs/images/click1-strength-2.5.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_strength=2.5 -D click1_wall_strength=0 -->
<img src="docs/images/click1-strength-2.5.png" alt="Click latch with click1_strength=2.5" />

#### Latch Wall Strength

The `click1_wall_strength` property controls the thickness of the wall behind the latch. This wall serves two purposes: It adds rigidity to the baseplate, and it prevents the click latch from bending too far. Note that the wall is measured per cell, so if you have two neighbouring cells, the actual wall thickness will be double this value. An example with `click1_wall_strength=2` (and reduced `click1_strength`):

<!-- openscad -o docs/images/click1-wall-strength-2.png --camera=0,0,0,40,0,10,100 -D plate_size='[84, 42]' -D click=true -D click_style=0 -D click1_strength=0.8 -D click1_wall_strength=2 -->
<img src="docs/images/click1-wall-strength-2.png" alt="Click latch with click1_wall_strength=2" />

Setting the wall strength to 0 disables the backing wall entirely:

<!-- openscad -o docs/images/click1-wall-strength-0.png --camera=0,0,0,40,0,10,100 -D plate_size='[84, 42]' -D click=true -D click_style=0 -D click1_wall_strength=0 -->
<img src="docs/images/click1-wall-strength-0.png" alt="Click latch with click1_wall_strength=0" />

#### Height

The `click1_height` property controls the height of the latch.

<!-- openscad -o docs/images/click1-height-0.5.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_height=0.5 -->
<img src="docs/images/click1-height-0.5.png" alt="Click latch with click1_height=0" />

#### Steepness

The arcs of the click latch follow a logistic curve, and `click1_steepness` changes the steepness of that curve. Steepness 0.1:

<!-- openscad -o docs/images/click1-steepness-0.1.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_steepness=0.1 -->
<img src="docs/images/click1-steepness-0.1.png" alt="Click latch with click1_steepness=0.1" />

Steepness 5:

<!-- openscad -o docs/images/click1-steepness-5.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D click=true -D click_style=0 -D click1_steepness=5 -->
<img src="docs/images/click1-steepness-5.png" alt="Click latch with click1_steepness=5" />

## Filler

If the baseplate is not a multiple of 42mm, there's some room that can't be used for a full-sized cell. There are different options for what to do with this space.

The filler algorithm can be configured with the `filler_x` and `filler_y` properties.

### None

In `None` mode, the remaining space is simply filled with padding.

<!-- openscad -o docs/images/filler-none.png --camera=0,0,0,40,0,10,150 -D plate_size='[71, 42]' -D filler_x=0 -->
<img src="docs/images/filler-none.png" alt="No filler" />

### Integer Fraction

In `Integer Fraction` mode, the remaining space is filled with reduced-size cells that are an integer fraction of the standard cell size. This is the default, configured to use half-size cells.

<!-- openscad -o docs/images/filler-half.png --camera=0,0,0,40,0,10,150 -D plate_size='[71, 42]' -D filler_x=1 -->
<img src="docs/images/filler-half.png" alt="Half-cell filler" />

> [!NOTE]
> The old `do_half_x` and `do_half_y` options have been removed.

You can change the fraction using the `filler_fraction` option, for example the value "3" for one-third size cells:

<!-- openscad -o docs/images/filler-third.png --camera=0,0,0,40,0,10,150 -D plate_size='[71, 42]' -D filler_x=1 -D filler_fraction=[3,3] -->
<img src="docs/images/filler-third.png" alt="Third-cell filler" />

### Dynamic

In `Dynamic` mode, the remaining space is used up completely by a flexibly size cell.

<!-- openscad -o docs/images/filler-dynamic.png --camera=0,0,0,40,0,10,150 -D plate_size='[71, 42]' -D filler_x=2 -->
<img src="docs/images/filler-dynamic.png" alt="Dynamic filler" />

Note that there is a minimum size of the dynamic filler cell, configured by `filler_minimum_size`. This ensures that the filler does not become so small that the geometry breaks. If the cell is too small, it will be added to the last cell instead, creating a cell that is slightly bigger than 42mm:

<!-- openscad -o docs/images/filler-dynamic-expand.png --camera=0,0,0,40,0,10,150 -D plate_size='[88, 42]' -D filler_x=2 -->
<img src="docs/images/filler-dynamic-expand.png" alt="Dynamic filler expanded" />

If you wish to only create larger cells, not smaller cells, you can set the minimum size to 42:

<!-- openscad -o docs/images/filler-dynamic-expand-always.png --camera=0,0,0,40,0,10,150 -D plate_size='[120, 42]' -D filler_x=2 -D filler_minimum_size=[42,42] -->
<img src="docs/images/filler-dynamic-expand-always.png" alt="Dynamic filler always expanded" />

## Lightweight

`hollow` skeletonizes the baseplate: instead of solid material between the cells, only a thin wall following the Gridfinity profile is printed. Neighbouring cells share a hollow channel, open towards the bed and closed at the top by a self-supporting 45° roof. Without magnets this roughly halves filament use and print time — a 4x4 plate drops from 20.6cm³ to 10.5cm³.

<!-- openscad -o docs/images/lightweight.png --camera=0,0,0,150,0,25,260 -D plate_size='[84, 84]' -D hollow=true -D connector_intersection_puzzle=false -D numbering=false -->
<img src="docs/images/lightweight.png" alt="Lightweight baseplate, seen from below" />

The same plate without `hollow`, also seen from below:

<!-- openscad -o docs/images/lightweight-off.png --camera=0,0,0,150,0,25,260 -D plate_size='[84, 84]' -D hollow=false -D connector_intersection_puzzle=false -D numbering=false -->
<img src="docs/images/lightweight-off.png" alt="Standard baseplate, seen from below" />

The top surface, the outer wall of each segment and the puzzle connectors stay solid, so segments link up the same way and the plate looks unchanged from above.

> [!NOTE]
> Hollow mode is incompatible with magnets and `solid_base`, because there is no material left to hold them. GridFlock refuses to render that combination.

### Click latch

Hollow mode works with the [ClickGroove](#clickgroove) latch (`click_style=1`), but not with the arc latch. The latch beam stays solid, with a short anchor at each end. Behind the beam, the gap stays open and the wall on the grid line is `hollow_wall` thick, with a 45° roof over the gap. The latch flexes the same as on a solid plate. A 4x4 plate with ClickGroove latches drops from 18.6cm³ to 13.1cm³.

<!-- openscad -o docs/images/lightweight-clickgroove.png --camera=0,0,0,150,0,25,260 -D plate_size='[84, 84]' -D hollow=true -D click=true -D click_style=1 -D connector_intersection_puzzle=false -D numbering=false -->
<img src="docs/images/lightweight-clickgroove.png" alt="Lightweight baseplate with ClickGroove latches, seen from below" />

### Wall thickness

`hollow_wall` sets the wall thickness. It is a *horizontal* thickness, which is what the slicer sees on each layer, so setting it to your nozzle diameter prints the plate as a single wall with no infill. The default 0.8mm is one wall on a 0.8mm nozzle, two to three on a 0.4mm nozzle.

<!-- openscad -o docs/images/lightweight-wall.png --camera=0,0,0,150,0,25,260 -D plate_size='[84, 84]' -D hollow=true -D hollow_wall=1.6 -D connector_intersection_puzzle=false -D numbering=false -->
<img src="docs/images/lightweight-wall.png" alt="Lightweight baseplate with thicker walls" />

### Connector fill

`hollow_connector_fill` keeps that much solid material around every puzzle connector, male and female. Setting it to 0 saves that material, but leaves the connectors weaker.

<!-- openscad -o docs/images/connector-fill.png --camera=0,0,0,180,0,0,60 -D plate_size='[84, 84]' -D bed_size='[60, 100]' -D hollow=true -D numbering=false -->
<img src="docs/images/connector-fill.png" alt="Intersection puzzle connectors with connector fill, seen from below" />

The same connectors with `hollow_connector_fill=0`:

<!-- openscad -o docs/images/connector-fill-off.png --camera=0,0,0,180,0,0,60 -D plate_size='[84, 84]' -D bed_size='[60, 100]' -D hollow=true -D hollow_connector_fill=0 -D numbering=false -->
<img src="docs/images/connector-fill-off.png" alt="Intersection puzzle connectors without connector fill, seen from below" />

### Open frame border

With [filler cells](#filler) turned off, the space that doesn't fit a whole cell becomes a border, split evenly between both sides, so the plate is symmetric. In hollow mode, that border stays solid by default, and on a plate with wide borders it is most of the material. Setting `hollow_padding` to `Open frame` keeps only an outer rim and a wall along the grid, both `hollow_wall` thick, plus a rib at every grid line that runs out to the rim. The rest of the border is open at the top and bottom. On a 200x150mm plate (4x3 cells with 16mm and 12mm borders), this drops the plate from 47.5cm³ to 12.2cm³.

Openings narrower than 3mm stay solid, so a narrow border doesn't change. Puzzle connectors and intersection holes keep the same material around them as in the cells, and on a chamfered edge the rim moves in by the chamfer.

<!-- openscad -o docs/images/lightweight-open-frame.png --camera=0,0,0,40,0,25,520 -D plate_size='[200, 150]' -D filler_x=0 -D filler_y=0 -D hollow=true -D hollow_padding=1 -D connector_intersection_puzzle=false -D numbering=false -->
<img src="docs/images/lightweight-open-frame.png" alt="Hollow plate with an open frame border" />

### Bottom lip

The Gridfinity profile ends in a 0.7mm lip that slopes back inwards. It is not functionally required; `remove_bottom_lip` replaces it with a straight continuation of the vertical section. This saves a little filament, removes the overhang where two cells meet, and gives the first layer a flat contact area instead of a knife edge.

<!-- openscad -o docs/images/bottom-lip.png --camera=0,0,0,150,0,25,140 -D plate_size='[42, 42]' -D remove_bottom_lip=true -D connector_intersection_puzzle=false -D numbering=false -->
<img src="docs/images/bottom-lip.png" alt="Baseplate with the bottom lip removed" />

It can be used on its own, and is always enabled in hollow mode, where the inward slope would taper the horizontally measured walls to nothing at the first layer.

## Corner radius

GridFlock generates plates with a corner radius of 4mm by default. This matches the Gridfinity corner radius, so when the plate size is a perfect multiple of 42, there is no gap.

<!-- openscad -o docs/images/corner-radius.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D magnets=false -->
<img src="docs/images/corner-radius.png" alt="Corner radius" />

You can configure the radius with the `plate_corner_radius` property, e.g. 1mm:

<!-- openscad -o docs/images/corner-radius-1.png --camera=0,0,0,40,0,10,100 -D plate_size='[42, 42]' -D magnets=false -D plate_corner_radius=1 -->
<img src="docs/images/corner-radius-1.png" alt="Corner radius 1mm" />

## Alignment

When the plate size is not a clean multiple of 42mm, the grid is centered by default. You can adjust this using the `alignment` option, which can be configured for each axis. A value of 0.5 will center the grid (the default):

<!-- openscad -o docs/images/align-center.png --camera=0,0,0,40,0,10,200 -D plate_size='[62, 62]' -D magnets=false -->
<img src="docs/images/align-center.png" alt="Center alignment" />

A lower value will shift the grid to the west/south direction:

<!-- openscad -o docs/images/align-west.png --camera=0,0,0,40,0,10,200 -D plate_size='[62, 62]' -D magnets=false -D alignment='[0,0.2]' -->
<img src="docs/images/align-west.png" alt="West alignment" />

A higher value will shift the grid to the east/north direction:

<!-- openscad -o docs/images/align-east.png --camera=0,0,0,40,0,10,200 -D plate_size='[62, 62]' -D magnets=false -D alignment='[0.8,1]' -->
<img src="docs/images/align-east.png" alt="East alignment" />

The plate size remains unchanged.

## Custom cell size

GridFlock uses Gridfinity Rebuilt under the hood. Grid dimensions are not hard-coded, so in principle it is possible to use GridFlock with a custom cell size. This is not tested and not exposed in the online generator.

<!-- openscad -o docs/images/custom-cell.png --camera=0,0,0,40,0,10,300 -D plate_size='[100, 100]' -D BASEPLATE_DIMENSIONS='[50, 33]' -D magnets=true -->
<img src="docs/images/custom-cell.png" alt="Custom cell configuration" />

## Solid base

For added stability, you can add a solid base to the grid plate using the `solid_base` option.

<!-- openscad -o docs/images/solid_base.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=false -D solid_base=5 -->
<img src="docs/images/solid_base.png" alt="Thumb screw with solid base" />

## Bottom Chamfer

You can add a chamfer to the edge of the plate using the `bottom_chamfer` option.

<!-- openscad -o docs/images/bottom-chamfer.png --camera=0,0,0,140,0,10,200 -D plate_size='[105, 63]' -D 'bed_size=[70, 70]' -D magnets=false -D bottom_chamfer='[1.5, 1.5, 1.5, 1.5]' -->
<img src="docs/images/bottom-chamfer.png" alt="Bottom chamfer" />

## Top Chamfer

Similarly, you can add a `top_chamfer` option.

<!-- openscad -o docs/images/top-chamfer.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D 'bed_size=[70, 70]' -D magnets=false -D top_chamfer='[1.5, 1.5, 1.5, 1.5]' -->
<img src="docs/images/top-chamfer.png" alt="Top chamfer" />

## Numbering

The number of each segment is embossed on the bottom of the segment to simplify assembly.

The depth of the embossing can be configured with `number_depth`. The size can be configured with `number_size`. The font can be configured with `number_font`.

<!-- openscad -o docs/images/numbering.png --camera=0,0,0,140,0,10,300 -D plate_size='[168, 168]' -D bed_size='[100,100]' -D magnets=false -->
<img src="docs/images/numbering.png" alt="Numbering from below" />

### Squeezed number

In rare cases, GridFlock may produce a segment that is only one cell wide, which leaves less room for the embossing. In that case, the smaller `number_squeeze_size` is used.

<!-- openscad -o docs/images/numbering-squeeze.png --camera=0,0,0,140,0,10,200 -D plate_size='[84, 84]' -D bed_size='[60,100]' -D magnets=false -->
<img src="docs/images/numbering-squeeze.png" alt="Squeezed numbering" />

## Plate Wall

The plate wall is an additional rim around the final plate. It can extend up and/or down. The thickness of the wall can be configured for each side using the `plate_wall_thickness` option. 

### Top plate wall

A top wall can be used to keep your bins from slipping off the plate.

<!-- openscad -o docs/images/wall-top.png --camera=0,0,0,40,0,20,200 -D plate_size='[84, 84]' -D magnets=false -D plate_wall_thickness='[1,1,1,1]' -D plate_wall_height='[5,0]' -->
<img src="docs/images/wall-top.png" alt="Top wall" />

### Bottom plate wall

A bottom wall can be used to keep your grid from slipping off e.g. a table, without requiring glue or screws to fix the grid in place.

> [!TIP]
> A bottom wall must be printed upside down. Use a brim to ensure bed adhesion. Magnets, solid base and other features may not be possible without supports.

<!-- openscad -o docs/images/wall-bottom.png --camera=0,0,0,140,0,20,200 -D plate_size='[84, 84]' -D magnets=false -D plate_wall_thickness='[1,1,1,1]' -D plate_wall_height='[0,5]' -->
<img src="docs/images/wall-bottom.png" alt="Bottom wall" />

### Variable wall height

The top and bottom wall height can also be adjusted individually for each corner using the `plate_wall_below` and `plate_wall_above` options. This allows you to create shelf-style grids. The following example has a plate wall thickness of 1mm on all sides except south, and a variable height of 20mm for the NW and NE corners.

<!-- openscad -o docs/images/wall-variable.png --camera=0,0,0,40,0,20,300 -D plate_size='[84, 84]' -D plate_wall_thickness='[1,1,0,1]' -D plate_wall_above='[0, 20, 20, 0]' -->
<img src="docs/images/wall-variable.png" alt="Shelf" />

> [!NOTE]
> Variable height does not currently render correctly with segmented baseplates.

## openGrid Adapter

**[Customizer with recommended openConnect layout](https://gridflock.yawk.at/#eyJwbGF0ZV9zaXplIjpbNDIsNDJdLCJwbGF0ZV93YWxsX3RoaWNrbmVzcyI6WzAsMSw0LDFdLCJwbGF0ZV93YWxsX2Fib3ZlIjpbMTQsMCwwLDE0XSwiYWRhcHRlcl9ub3J0aCI6dHJ1ZSwiYWRhcHRlcl9lYXN0Ijp0cnVlLCJhZGFwdGVyX3NvdXRoIjp0cnVlLCJhZGFwdGVyX3dlc3QiOnRydWV9)**

You can use GridFlock to generate Gridfinity "shelves" that can be attached to an [openGrid](https://www.opengrid.world/) system. Configure a plate wall of sufficient height, and then enable `adapter_north`, `adapter_east`, `adapter_west`, or `adapter_south`. For example, the following shelf has been generated with `plate_wall_thickness=[0,1,1,1]` (1mm wall everywhere except north) and `plate_wall_above=[20,0,0,20]` (20mm wall at south-east and south-west corners):

<!-- openscad -o docs/images/adapter-simple.png --camera=0,0,0,60,0,20,100 -D plate_size='[42, 42]' -D adapter_south=true -D adapter_mode=6 -D plate_wall_thickness='[0,1,1,1]' -D plate_wall_above='[20,0,0,20]' -->
<img src="docs/images/adapter-simple.png" alt="Shelf" />

Note that openConnect is preferred over directly printing openGrid snaps, see below.

The wall will automatically be filled with as many adapters as possible:

<!-- openscad -o docs/images/adapter-multi.png --camera=0,0,0,60,0,20,100 -D plate_size='[88, 42]' -D adapter_south=true -D adapter_mode=6 -D plate_wall_thickness='[0,1,1,1]' -D plate_wall_above='[20,0,0,20]' -->
<img src="docs/images/adapter-multi.png" alt="Shelf" />

> [!NOTE]
> Adapters do not render correctly with segmented baseplates.

### Adapter types

GridFlock offers various adapter variants.

#### Standard openGrid

You can print the standard openGrid connector directly onto the wall. Normal and lite, directional and non-directional variants are available. There is also a "vertical" variant of each which cuts a 45° angle from the bottom of each connector which makes printing without supports possible, but reduces strength.

> [!NOTE]
> The printability vs strength tradeoff is substantial with this adapter. The vertical variants don't stay in place nearly as well, but the non-vertical type is very difficult to print. The openConnect system described below is the preferred option for connecting to openGrid.

The standard connector works with standard openGrid plates, but not lite plates:

<!-- openscad -o docs/images/opengrid-standard.png --camera=0,0,0,60,0,20,100 -D plate_size='[42, 42]' -D adapter_south=true -D adapter_mode=0 -D plate_wall_thickness='[0,1,1,1]' -D plate_wall_above='[20,0,0,20]' -->
<img src="docs/images/opengrid-standard.png" alt="Standard connector" />

The lite connector works with all openGrid plates, but has reduced strength:

<!-- openscad -o docs/images/opengrid-lite.png --camera=0,0,0,60,0,20,100 -D plate_size='[42, 42]' -D adapter_south=true -D adapter_mode=1 -D plate_wall_thickness='[0,1,1,1]' -D plate_wall_above='[20,0,0,20]' -->
<img src="docs/images/opengrid-lite.png" alt="Lite connector" />

The directional connector has increased strength:

<!-- openscad -o docs/images/opengrid-directional.png --camera=0,0,0,60,0,20,100 -D plate_size='[42, 42]' -D adapter_south=true -D adapter_mode=2 -D plate_wall_thickness='[0,1,1,1]' -D plate_wall_above='[20,0,0,20]' -->
<img src="docs/images/opengrid-directional.png" alt="Directional connector" />

The vertical variants make the connector actually printable:

<!-- openscad -o docs/images/opengrid-vertical.png --camera=0,0,0,60,0,20,100 -D plate_size='[42, 42]' -D adapter_south=true -D adapter_mode=4 -D plate_wall_thickness='[0,1,1,1]' -D plate_wall_above='[20,0,0,20]' -->
<img src="docs/images/opengrid-vertical.png" alt="Vertical connector" />

#### openConnect

[openConnect](https://www.printables.com/model/1559478-openconnect-opengrids-own-connector-system) is a system that adds a separately printed connector in between GridFlock and openGrid. This makes vertical printing a breeze without compromising attachment strength.

Since the GridFlock side of the connector is recessed, this requires a thicker wall of ~4mm, but vertical height can be lower.

<!-- openscad -o docs/images/openconnect-standard.png --camera=0,0,0,60,0,20,100 -D plate_size='[42, 42]' -D adapter_south=true -D adapter_mode=10 -D plate_wall_thickness='[0,1,4,1]' -D plate_wall_above='[14,0,0,14]' -->
<img src="docs/images/openconnect-standard.png" alt="Standard openConnect" />

There is also a "lock" variant that increases the connection strength to the openConnect interconnect. This connection is so strong that you may need a hammer to install the interconnect. This is my preferred option.

## Intersection Holes

<a name="vertical-screws"></a>

Holes can be added at cell intersections. By default, these are vertical screw holes that can be used to screw down the plate. Alternatively, they can be [magnet pockets](#intersection-magnets) that hold the plate on a metal surface. The holes can be placed at various positions depending on use case, see [hole locations](#hole-locations).

<!-- openscad -o docs/images/vscrews.png --camera=0,0,0,40,0,10,400 -D plate_size='[336, 210]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_plate_corners=true -D vertical_screw_segment_corners=true -D vertical_screw_other=true -->
<img src="docs/images/vscrews.png" alt="Vertical screws" />

### Screw dimensions

The screw diameter can be configured with `vertical_screw_diameter`.

<!-- openscad -o docs/images/vscrews-diameter.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=false -D vertical_screw_other=true -D vertical_screw_segment_corners=true -D vertical_screw_plate_corners=true -D vertical_screw_diameter=2 -->
<img src="docs/images/vscrews-diameter.png" alt="Vertical screw diameter" />

GridFlock can also make space for countersunk screws. The dimensions of the countersunk head should be specified using `vertical_screw_countersink_top`. The first value of this vector is the diameter of the head, and the second value the height of the head until the screw shaft. The below example uses `[6, 2.5]`, which are typical dimensions for an M3 countersunk screw.

<!-- openscad -o docs/images/vscrews-countersink.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=false -D vertical_screw_other=true -D vertical_screw_segment_corners=true -D vertical_screw_plate_corners=true -D vertical_screw_countersink_top='[6, 2.5]' -->
<img src="docs/images/vscrews-countersink.png" alt="Vertical screw countersunk" />

A similar option exists for a counterbore recess.

<!-- openscad -o docs/images/vscrews-counterbore.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=false -D vertical_screw_other=true -D vertical_screw_segment_corners=true -D vertical_screw_plate_corners=true -D vertical_screw_counterbore_top='[6, 2.5]' -->
<img src="docs/images/vscrews-counterbore.png" alt="Vertical screw counterbore" />

If you combine the two options, the counterbore slot is placed above the countersink slot. You can use this to recess the countersunk head into the grid, to avoid interfering with the wider part of a bin.

<!-- openscad -o docs/images/vscrews-counterboth.png --camera=0,0,0,30,0,10,200 -D plate_size='[105, 63]' -D magnets=false -D vertical_screw_other=true -D vertical_screw_segment_corners=true -D vertical_screw_plate_corners=true -D solid_base=5 -D vertical_screw_counterbore_top='[6, 4]' -D vertical_screw_countersink_top='[6, 2.5]' -->
<img src="docs/images/vscrews-counterboth.png" alt="Vertical screw counterbore + countersunk" />

### Intersection magnets

Setting `vertical_screw_style` to `Magnet` replaces the screw holes with magnet pockets on the bottom of the plate. These magnets hold the plate itself in place on a metal surface, such as a steel drawer. They are independent of the [bin magnets](#magnets) described above.

<!-- openscad -o docs/images/vmagnets.png --camera=0,0,0,140,0,10,230 -D plate_size='[168, 84]' -D magnets=false -D vertical_screw_style=1 -D vertical_screw_plate_corners=true -D vertical_screw_other=true -->
<img src="docs/images/vmagnets.png" alt="Intersection magnets" />

By default, the pockets are open at the bottom. The magnets can be glued in, or press-fit by tuning `vertical_screw_magnet_diameter`. Even loose magnets will keep the plate from sliding around, but they won't hold the plate in place when it's lifted. See [magnet floor](#magnet-floor) for alternatives.

The magnets use the same [locations](#hole-locations) as screws. Note that intersections on the plate edge often have no room for a magnet, and intersections on segment edges interfere with the intersection puzzle connector.

#### Magnet dimensions

The pocket size is configured with `vertical_screw_magnet_diameter` and `vertical_screw_magnet_height`. The defaults fit standard 6x2mm magnets.

#### Press-fit pocket

Setting `vertical_screw_magnet_shape` to `Octagon` cuts an octagonal pocket. `vertical_screw_magnet_diameter` is then the distance between opposite flats. The flats grip the magnet, and the corners leave room for the plastic that the magnet pushes aside, so the magnets can be pressed in without glue. Set the diameter a little below the magnet diameter, e.g. 5.8mm for 6mm magnets, and tune it for your printer.

<!-- openscad -o docs/images/vmagnets-octagon.png --camera=21,0,0,150,0,25,45 -D plate_size='[126, 84]' -D magnets=false -D vertical_screw_style=1 -D vertical_screw_plate_corners=true -D vertical_screw_magnet_shape=1 -D vertical_screw_magnet_diameter=5.8 -->
<img src="docs/images/vmagnets-octagon.png" alt="Octagonal press-fit magnet pocket" />

#### Magnet chamfer

`vertical_screw_magnet_chamfer` chamfers the bottom edge of a pocket that is open at the bottom. It guides the magnet into the pocket, and makes up for elephant foot, which otherwise narrows the bottom of the pocket. The first value is how far the chamfer widens the pocket, the second value its height. The default `[0.2, 0.35]` is taken from [CLICKbase Refined](https://www.printables.com/model/1487592), and its height is more than one layer at all common layer heights. The chamfer follows the pocket shape, and setting either value to 0 disables it. Pockets with a floor don't get a chamfer.

#### Magnet floor

`vertical_screw_magnet_floor` adds a floor below the pocket, which keeps the magnets in the plate without glue. A value of 0.25mm or one or two layers is enough. A floor reduces the magnet strength a bit, because the magnet is further away from the metal surface.

With a floor, the pocket is fully enclosed, so you have to pause the print at the top of the pocket to insert the magnets. Alternatively, you can set `vertical_screw_magnet_height` to a value larger than the plate height (e.g. 10). The pocket then extends all the way through the plate, and the magnets can be pushed in from the top after printing:

<!-- openscad -o docs/images/vmagnets-open-top.png --camera=21,0,0,40,0,10,100 -D plate_size='[126, 84]' -D magnets=false -D vertical_screw_style=1 -D vertical_screw_plate_corners=true -D vertical_screw_magnet_floor=0.25 -D vertical_screw_magnet_height=10 -->
<img src="docs/images/vmagnets-open-top.png" alt="Intersection magnets inserted from the top" />

> [!NOTE]
> The hole cuts into the corners of the gridfinity profile a bit. This should not matter for most bins.

#### Magnet release hole

A small hole goes through the whole plate at each magnet pocket. It lets you push the magnet out with a needle: through the top for pockets that are open at the bottom, or through the floor for pockets that are open at the top. The diameter is configured with `vertical_screw_magnet_release_diameter`, and setting it to 0 disables the hole.

<!-- openscad -o docs/images/vmagnets-release.png --camera=21,0,0,140,0,10,60 -D plate_size='[126, 84]' -D magnets=false -D vertical_screw_style=1 -D vertical_screw_plate_corners=true -->
<img src="docs/images/vmagnets-release.png" alt="Magnet release hole" />

### Hole locations

<a name="screw-locations"></a>

During the generation process, each intersection is classified into one of five categories. Each of these categories can have holes enabled separately.

#### Plate corners

Setting `vertical_screw_plate_corners` enables screws at _plate_ corners (not _segment_!). By default, the plate corner is at the intersection that is one cell away from the plate edge.

<!-- openscad -o docs/images/vscrews-plate-corners.png --camera=0,0,0,40,0,10,400 -D plate_size='[336, 210]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_plate_corners=true -->
<img src="docs/images/vscrews-plate-corners.png" alt="Vertical screws at plate corners" />

Using the `vertical_screw_plate_corner_inset` property (default 1,1), a different intersection can be selected as the plate corner. In the below example, the property has been set to `[1,2]`, which selects the second intersection in the y direction as the plate corner, instead of the first.

<!-- openscad -o docs/images/vscrews-plate-corners-mod.png --camera=0,0,0,40,0,10,400 -D plate_size='[336, 210]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_plate_corners=true -D vertical_screw_plate_corner_inset='[1,2]' -->
<img src="docs/images/vscrews-plate-corners-mod.png" alt="Vertical screws at plate corners" />

#### Plate edges

Setting `vertical_screw_plate_edges` enables screws at _plate_ edges. These edges often don't have room for a screw, but if there's padding, it might work.

<!-- openscad -o docs/images/vscrews-plate-edges.png --camera=0,0,0,40,0,10,400 -D plate_size='[346, 220]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_plate_edges=true -->
<img src="docs/images/vscrews-plate-edges.png" alt="Vertical screws at plate edges" />

#### Segment corners

Setting `vertical_screw_segment_corners` enables screws at _segment_ corners. Similar to plate corners, the exact behavior can be configured using the `vertical_screw_segment_corner_inset` property.

> [!NOTE]
> In the below example, some of the segment corners are also plate corners. `vertical_screw_plate_corners` is disabled, so those intersections do not get a screw hole. You can enable both properties if you want screw holes in all segment corners.

<!-- openscad -o docs/images/vscrews-segment-corners.png --camera=0,0,0,40,0,10,400 -D plate_size='[336, 210]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_segment_corners=true -->
<img src="docs/images/vscrews-segment-corners.png" alt="Vertical screws at segment corners" />

#### Segment edges

Setting `vertical_screw_segment_edges` enables screws at _segment_ edges. This can interfere with the intersection puzzle connector, so this combination is not recommended.

<!-- openscad -o docs/images/vscrews-segment-edges.png --camera=0,0,0,40,0,10,400 -D plate_size='[336, 210]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_segment_edges=true  -D connector_intersection_puzzle=false -D connector_edge_puzzle=true -->
<img src="docs/images/vscrews-segment-edges.png" alt="Vertical screws at segment edges" />

#### Other intersections

Any intersections that do not fall under the above criteria can be configured using the `vertical_screw_other` setting.

<!-- openscad -o docs/images/vscrews-else.png --camera=0,0,0,40,0,10,400 -D plate_size='[336, 210]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_other=true -->
<img src="docs/images/vscrews-else.png" alt="Vertical screws at other locations" />

#### Combined

Vertical screw locations can be combined as needed. A common combination would be `vertical_screw_plate_corners`, `vertical_screw_segment_corners` and `vertical_screw_other`, which only leaves the segment edges without screws.

<!-- openscad -o docs/images/vscrews-most.png --camera=0,0,0,40,0,10,400 -D plate_size='[336, 210]' -D 'bed_size=[180, 250]' -D magnets=false -D vertical_screw_other=true -D vertical_screw_segment_corners=true -D vertical_screw_plate_corners=true -->
<img src="docs/images/vscrews-most.png" alt="Vertical screws at most locations" />

## Horizontal Screws

Horizontal screws are used to attach the plate on the side. Enable screws for individual edges with the `horizontal_screw_wall_north`, `horizontal_screw_wall_east`, `horizontal_screw_wall_south`, and `horizontal_screw_wall_west` options. The screws will be placed in the middle of each cell.

<!-- openscad -o docs/images/hscrews.png --camera=0,0,0,40,0,10,400 -D plate_size='[84, 84]' -D plate_wall_thickness='[3, 0, 0, 0]' -D plate_wall_height='[5, 0]' -D horizontal_screw_wall_north=true -->
<img src="docs/images/hscrews.png" alt="Horizontal screws" />

Similar to vertical screws, the screw head can be customized with `horizontal_screw_countersink_top` and `horizontal_screw_counterbore_top`. 

The exact hole position can be adjusted using `horizontal_screw_offset`. By default, the hole will be centered vertically on the plate or any wall.

## Thumb Screw

[Gridfinity Refined](https://www.printables.com/model/413761-gridfinity-refined) has a thumb screw design to screw bins securely into base plates. GridFlock can generate a compatible thumb screw hole with the `thumbscrews` option.

<!-- openscad -o docs/images/thumb-screw-magnet.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=true -D magnet_style=0 -D magnet_frame_style=0 -D thumbscrews=true -->
<img src="docs/images/thumb-screw-magnet.png" alt="Thumb screw with solid magnet frame" />

Note that in order to add a thumb screw hole, there must be something to cut the hole out of. In the above example, that is a solid frame magnet. Alternatively, you can also use a `solid_base`:

<!-- openscad -o docs/images/thumb-screw-base.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=false -D solid_base=5 -D thumbscrews=true -->
<img src="docs/images/thumb-screw-base.png" alt="Thumb screw with solid base" />

Or you can use press-fit magnets with a solid base:

<!-- openscad -o docs/images/thumb-screw-base-magnet.png --camera=0,0,0,40,0,10,200 -D plate_size='[105, 63]' -D magnets=true -D solid_base=5 -D thumbscrews=true -->
<img src="docs/images/thumb-screw-base-magnet.png" alt="Thumb screw with solid base and press-fit magnets" />

For the last option, a longer screw design is required, for example the stackable screw design from Gridfinity Refined.

## Segmentation

To produce models that fit the print bed, GridFlock splits the baseplate into _segments_. The segmentation algorithms compromise between different priorities in segment sizing.

The base plate is first split along the x axis (horizontally) and those pieces are further split along the y axis (vertically).

### Horizontal

Along the x axis, the plate is split into roughly equally sized segments by default. This is called the "ideal" algorithm.

<!-- openscad -o docs/images/segment-x-ideal.png --camera=0,0,0,40,0,10,400 -D plate_size='[252, 84]' -D bed_size='[180, 180]' -D magnets=false -D connector_intersection_puzzle=false -->
<img src="docs/images/segment-x-ideal.png" alt="Ideal segmentation algorithm" />

With the `x_segment_algorithm` property, you can also select the "incremental" algorithm. With this algorithm, the plate is split into pieces that are as large as possible, and the last piece is sized to use the remaining space. In this example, the printer can print four cells at a time, so the first segment is four cells wide:

<!-- openscad -o docs/images/segment-x-incremental.png --camera=0,0,0,40,0,10,400 -D plate_size='[252, 84]' -D bed_size='[180, 180]' -D magnets=false -D connector_intersection_puzzle=false -D x_segment_algorithm=1 -->
<img src="docs/images/segment-x-incremental.png" alt="Incremental segmentation algorithm" />

When using the incremental algorithm, you can also override the size of the first segment using the `x_column_count_first` property.

<!-- openscad -o docs/images/segment-x-incremental-override.png --camera=0,0,0,40,0,10,400 -D plate_size='[252, 84]' -D bed_size='[180, 180]' -D magnets=false -D connector_intersection_puzzle=false -D x_segment_algorithm=1 -D x_column_count_first=1 -->
<img src="docs/images/segment-x-incremental-override.png" alt="Incremental segmentation alogirthm with cell count override (x splitting)" />

Note that the incremental algorithm has a few extra constraints, such as forbidding a last segment without cells. These constraints are satisfied by shrinking the first segment, so the first segment may not be the maximum size in all cases.

### Vertical

Vertical splitting is more complicated. The goal here is to avoid intersections where four segments meet at a corner. For this reason, there are actually two different segmentations on the y direction, which alternate. These segmentations never have a separation at the same position (they are _staggered_).

Both segmentations are planned using the incremental algorithm described above, with some adjustments to avoid single-cell segments where possible.

<!-- openscad -o docs/images/segment-y.png --camera=0,0,0,40,0,10,600 -D plate_size='[84, 252]' -D bed_size='[50, 180]' -D magnets=false -D connector_intersection_puzzle=false -->
<img src="docs/images/segment-y.png" alt="Y axis segementation" />

You can override the cell count for the first segment of each plan using the `y_row_count_first` property.

<!-- openscad -o docs/images/segment-y-override.png --camera=0,0,0,40,0,10,600 -D plate_size='[84, 252]' -D bed_size='[50, 180]' -D magnets=false -D connector_intersection_puzzle=false -D y_row_count_first='[1, 1]' -->
<img src="docs/images/segment-y-override.png" alt="Incremental segmentation alogirthm with cell count override (y splitting)" />

### Separate edge padding

By default, positive edge padding is attached to the outer baseplate segments. Enable `separate_edge_padding` to generate positive edge padding as separate printable strips instead. The strips are planned as normal segments, so they include the connectors needed to attach them to the neighboring baseplate segments. Note that if the padding is small, connectors may not fully fit.

<!-- openscad -o docs/images/separate-edge.png --camera=0,0,0,40,0,10,600 -D plate_size='[180, 180]' -D bed_size='[100, 100]' -D connector_intersection_puzzle=true -D separate_edge_padding=true -->
<img src="docs/images/separate-edge.png" alt="Separate edge padding" />

## Edge Adjustment

The basic GridFlock cell placement algorithm is simple: Fit as many cells into the configured `plate_size`, and evenly distribute any remaining space as padding along the edges.

<!-- openscad -o docs/images/edge-adjustment-default.png --camera=0,0,0,40,0,10,400 -D plate_size='[104, 104]' -D magnets=false -->
<img src="docs/images/edge-adjustment-default.png" alt="Default edge adjustment" />

In some cases, you may want to modify this behavior using the `edge_adjust` property. This property is added to the padding on each of the four sides _after_ the cell placement calculation.

> [!NOTE]
> Because the edge adjustment is added to the padding, it will add or remove from the final plate size!

### Shifting the grid

> [!NOTE]
> It is easier to use the alignment option for this.

You may want to move the generated grid so that it is not centered on the plate. In the below example, I've shifted the grid 5mm to the north and 10mm to the east using `edge_adjust=[-5, -10, 5, 10]` Note that the adjustment values for east and west / north and south even out so that the final plate size remains unchanged.

<!-- openscad -o docs/images/edge-adjustment-shift.png --camera=0,0,0,40,0,10,400 -D plate_size='[104, 104]' -D magnets=false -D edge_adjust='[-5, -10, 5, 10]' -->
<img src="docs/images/edge-adjustment-shift.png" alt="Shifting the grid using edge adjustment" />

### Adding empty space

If you do not want to generate grid cells on the full grid, you can use the edge adjustment to add padding. Below, the plate_size is `[42, 42]`, but `edge_adjust=[50, 0, 0, 0]` adds another 50mm space on the north side.

<!-- openscad -o docs/images/edge-adjustment-pad.png --camera=0,0,0,40,0,10,400 -D plate_size='[42, 42]' -D magnets=false -D edge_adjust='[50, 0, 0, 0]' -->
<img src="docs/images/edge-adjustment-pad.png" alt="Adding padding using edge adjustment" />

### Squeezing in extra cells

If your plate is slightly too large for where you want to put it, but you don't want to lose any grid cells, you can use edge adjustment to cut off a bit. In the below example, a plate size of 84x84 is combined with `edge_adjust=[0, -2, 0, -2]`, cutting off 2mm on the east and west sides. The final plate is only 80mm wide.

<!-- openscad -o docs/images/edge-adjustment-cut.png --camera=0,0,0,40,0,20,300 -D plate_size='[84, 84]' -D magnets=false -D edge_adjust='[0, -2, 0, -2]' -->
<img src="docs/images/edge-adjustment-cut.png" alt="Cutting the grid using edge adjustment" />

If you do this, you may of course have trouble fitting bins into the empty space.

## Top Slice

Using the `top_slice` option, you can cut off a bit of the top of the baseplate:

<!-- openscad -o docs/images/top-slice.png --camera=0,0,0,40,0,20,130 -D plate_size='[84, 42]' -D top_slice=0.5 -->
<img src="docs/images/top-slice.png" alt="Top Slice" />

This can be useful when the baseplate is printed upside down, to increase contact area with the print bed.

## Stacked Print

In stacked print mode, segments are placed above each other with a slight gap in between. With the right print settings, this can allow you to print all the segments at once.

> [!WARNING]
> For very basic plates with no padding or filler cells stacked printing works well, but many features will result in overhangs that may be difficult to print.

<!-- openscad -o docs/images/stacked-print.png --camera=42,42,0,40,0,20,200 -D plate_size='[84, 126]' -D bed_size='[100,100]' -D stacked_print=true -->
<img src="docs/images/stacked-print.png" alt="Stacked print" />

### Segment Gap

Segments are placed on top of each other with a slight gap. The base of each segment is placed at a multiple of `stacked_print_layer_height`. The gap is at least `stacked_print_min_gap` high, but may be slightly larger to reach the next print layer.

> [!NOTE]
> The layer height has a big impact on print quality. A gap that is too small may make the segments inseperable, while a gap that is too large easily leads to print failures due to unsupported surfaces. A layer height of 0.2 with the default gap works in my testing.

The default `stacked_print_min_gap` is 0.5. That means that the gap between segments will be 0.5 to 1.5 layers:

<!-- openscad -o docs/images/stacked-print-gap-normal.png --camera=21,21,0,90,0,0,70 -D plate_size='[42, 42]' -D stacked_print=true -D stacked_print_duplicates=2 -->
<img src="docs/images/stacked-print-gap-normal.png" alt="Slight gap between segments" />

Here's an example with an exaggerated `stacked_print_min_gap` of 8 layers:

<!-- openscad -o docs/images/stacked-print-gap-exaggerated.png --camera=21,21,0,90,0,0,70 -D plate_size='[42, 42]' -D stacked_print=true -D stacked_print_duplicates=2 -D stacked_print_min_gap=8 -->
<img src="docs/images/stacked-print-gap-exaggerated.png" alt="Slight gap between segments" />

### Duplicates

If you need multiple of the same baseplate, you can use the `stacked_print_duplicates` option to repeat each segment multiple times:

<!-- openscad -o docs/images/stacked-print-duplicate.png --camera=42,42,0,40,0,20,200 -D plate_size='[84, 126]' -D bed_size='[100,100]' -D stacked_print=true -D stacked_print_duplicates=3 -->
<img src="docs/images/stacked-print-duplicate.png" alt="Duplicate stacked print" />

### Flipping

In order to reduce overhangs, segments are "flipped" and print on their heads. The bottom segment is not flipped by default. You can control this flipping behavior using the `stacked_print_flip` and `stacked_print_flip_first` options. Both options can be set to either not flip, flip east-to-west (rotate 180° around y axis), or flip north-to-south (rotate 180° around x axis).

### Top Slice

Enabling stacked print automatically _adds_ to the [top slice](#top-slice) to increase contact area. The value that is added is configurable through `stacked_print_slice`.

## Cell override

For really weird use cases, you can override the content of individual cells using the `cell_override` option. Due to openscad limitations, this option is a string. Each character corresponds to a particular override style. Cells are counted from west to east and then from south to north: For a 2x2 grid, the first character customizes the lower left (SW) cell, the second character the lower right (SE) cell, the third the upper left (NW) cell, and the last character the upper right (NE) cell.

### Normal cell

A character `c` produces a normal cell. The override string is `cccc`:

<!-- openscad -o docs/images/override-normal.png --camera=0,0,0,40,0,20,300 -D plate_size='[104, 104]' -D magnets=false -D 'cell_override="cccc"' -->
<img src="docs/images/override-normal.png" alt="Normal cell override" />

### Solid

A character `s` produces a solid fill. The override string is `cssc`:

<!-- openscad -o docs/images/override-solid.png --camera=0,0,0,40,0,20,300 -D plate_size='[104, 104]' -D magnets=false -D 'cell_override="cssc"' -->
<img src="docs/images/override-solid.png" alt="Solid cell override" />

### Empty

A character `s` produces an empty cell. The override string is `ceec`:

<!-- openscad -o docs/images/override-empty.png --camera=0,0,0,40,0,20,300 -D plate_size='[104, 104]' -D magnets=false -D 'cell_override="ceec"' -->
<img src="docs/images/override-empty.png" alt="Empty cell override" />

### Irregular Shapes

The cell override feature can be used to create grids with irregular shapes. Let's say we want to create a plate with this shape:

<!-- openscad -o docs/images/irregular-base-shape.png --camera=0,0,0,40,0,20,600 -D mode=1 docs/irregular/irregular.scad -->
<img src="docs/images/irregular-base-shape.png" alt="Base shape for the irregular plate" />

One way to do this is to cut a rectangular base plate with this shape, e.g. in the slicer. But if we do this with a regular base plate, we get this result:

<!-- openscad -o docs/images/irregular-no-override.png --camera=0,0,0,40,0,20,600 -D mode=2 docs/irregular/irregular.scad -->
<img src="docs/images/irregular-no-override.png" alt="Irregular plate with no cell override" />

With cell overrides, we can selectively fill some of the cells so that only the "full" cells remain.

<!-- openscad -o docs/images/irregular-override.png --camera=0,0,0,40,0,20,600 -D mode=3 docs/irregular/irregular.scad -->
<img src="docs/images/irregular-override.png" alt="Irregular plate with cell override" />

## Building from source

The source file cannot be immediately opened in OpenScad. There is a dependency on Gridfinity Rebuilt, and some polygons are loaded from SVG files.

1. Install [`just`](https://just.systems/) and [`uv`](https://docs.astral.sh/uv/)
2. Clone the repository
3. Initialize the git submodules
4. Run `just paths` to extract the puzzle connector paths from the SVG
5. Now you can open `gridflock.scad` using OpenScad (development build required)

## Why the name?

Since the segments lock together, I considered "GridLock", but that's not a googleable word. I added the F from "Gridfinity" to make the name unique. You can also consider the set of segments that this project generates a "flock".
