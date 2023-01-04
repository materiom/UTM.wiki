# Off the shelf mechanical parts bill of materials and unusual tooling

This list details off the shelf mechanical components and fasteners required. It also lists additional tooling that was bought to enable construction of the prototype instrument. Studying the rest of this section is strongly recommend, as access to a certain amount of tooling is assumed, especially in the "Drilling and finishing of laser cut steel parts (+ other minor operations)" section.



Include linear scale and bracket material on BOM
.
.
.
.
.


# Effects of part specifications on instrument design

Before proceeding with instrument construction, consult the separate section on the effects of part specifications on the overall instrument design. There are a number of commercial components that are dimensionally coupled to the rest of the design, feature dimensions that are not industry standardised and their continued future availability cannot be guaranteed. The most significant include the linear actuator, the highest capacity load cell, and the linear slide rails.

# Ordering of laser cut steel parts

The UTM is predominantly build around a set of laser cut steel parts from 4 thicknesses of mild steel plate: 4mm, 8mm 12mm and 25mm. The parts will need to be ordered from a suitable local laser cutting company. The design of the load carrying parts assume a grade of steel equal to or better than "S275" - i.e. a yield strength of 275MPa. A higher strength grade of steel can of course be used.

There are a number of points to be familiar with when ordering your parts.

This steel was carried off the shelf by the company used to build the prototype instrument (Charles Day (Steels) Ltd, Sheffield, UK). Your company may or may not carry steel "on the shelf" for cutting - inquire with your company.

Depending on your suppliers operating model, they may or may not charge a surcharge for each discrete thickness cut. The prototype design was originally based around 8, 12, and 25mm thick steel to keep the number of different thicknesses to a minimum. Some 8mm parts have been transitioned to 4mm in this documented design to reduce weight and material cost since their thickness change is minimally critical (only affecting bolt lengths) and since in hindsight our supplier did not charge for handling additional thicknesses of material. These parts can be changed back to 8mm if desired, depending on your circumstances.

Depending on your supplier's facilities/capabilities/laser power, different thickness parts may have different limitations on minimum feature sizes and hole diameters, as well as typical tolerances. The prototype was successfully built with +/- 0.25mm tolerances on all parts spanning two cut faces, except for the 25mm parts at +/- 0.75mm. Your supplier will likely be surprised with very small size of some of the 25mm thick parts for the clamps, however this did not prove an apparent problem with our supplier.

Some laser cutting companies can take a stack of CAD files, one for each discrete part, along with quantities required. On one hand, their operating practice may be to nest your parts with jobs from other customers. On the other hand, they may charge by square area of each part, rather than actual material in your part. To make this process simpler and reduce costs, files are described below with parts already nested in a modestly optimum fashion for each material thickness. This layout could be improved further if desired (e.g. common cut lines shared by parts).

Stock sheet steel tends have a degree of bow associated with it, which as will be illustrated later in the build process, and this can be critically significant over a long length of material. In the table below, a number of parts have been explicitly mirrored in the CAD file layout and their orientation maintained between the mirrored parts such that bow in the aligned directions will cancel out when they are bolted together. This is mechanically critical on parts listed as "required": parts that form the lever assembly. The pivot arm was successfully approximated to this, consisting of 8+12+8mm plates in the prototype build. For parts with "preferable" listed, the function is more to aid with assembly or cosmetic (i.e. square/parallel feet, guard frame, etc). _When the files are passed to the company, the fact that some parts have critical relative alignment in the file must be pointed out in case they do rearrange the file contents._

A number of parts include etched targets. These targets are for holes that need to be smaller than the allowable minimum hole sizes for laser cutting - mostly for holes that need threading (tapping). The locations of these etched marks are highlighted in separate files and and the number of targets on each part included in the table. _These files will need also passing to your company and clear instructions given that the features shown are to be etched and not cut._

If any components of the instrument are modified from the FreeCAD files in the future, the 30mm holes (Side mounting plate/pivot arm/lever arms) will need togging to construction lines and their respective 13mm diameter pilot holes toggled to normal lines before DXF export. The crosshairs inside holes which are to be etched also need toggling to normal lines for them to appear on the export.

Please see the "future instrument revisions and additions" section for additional parts that may be desired to include in the laser cutting order. The numbering system used here is to encourage incorporation of future additional components into these master files.

4mm cut layout image:

<p text-align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/4mm%20CAD%20file%20part%20layout.PNG" alt="Layout of 4mm CAD file" max-height="700px"/>
</p>

4mm cut etched marks image:

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/4mm%20CAD%20file%20etch%20targets.PNG" alt="Etch marks in 4mm CAD file" max-height="700px"/>
</p>

8mm cut layout image:

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/8mm%20CAD%20file%20part%20layout.PNG" alt="Layout of 8mm CAD file" max-height="700px"/>
</p>

8mm cut etched marks image:

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/8mm%20CAD%20file%20etch%20targets.PNG" alt="Etch marks in 8mm CAD file" max-height="700px"/>
</p>

12mm cut layout image:

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/12mm%20CAD%20file%20part%20layout.PNG" alt="Layout of 12mm CAD file" max-height="700px"/>
</p>

12mm cut etched marks image:

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/12mm%20CAD%20file%20etch%20targets.PNG" alt="Etch marks in 12mm CAD file" max-height="700px"/>
</p>

25mm cut layout image:

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/25mm%20CAD%20file%20part%20layout.PNG" alt="Layout of 25mm CAD file" max-height="700px"/>
</p>

25mm cut etched marks image:

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/25mm%20CAD%20file%20etch%20targets.PNG" alt="Etch marks in 25mm CAD file" max-height="700px"/>
</p>











| CAD File reference number | Source FreeCAD file | Number of etched drill targets | Number in 4mm | Number in 8mm | Number in 12mm | Number in 25mm | Mirroring? |
| :-:                         | :--                                                              | :-: | :-: | :-: | :-: | :-: | :-:        |
| 4-1                         | Enclosure ends U bracket with rail end holes.FCStd               | 0   | 2   | 0   | 0   | 0   | N/A        |
| 4-2                         | Enclosure ends U bracket without rail end holes.FCStd            | 0   | 2   | 0   | 0   | 0   | N/A        |
| 4-3                         | Enclosure middle U bracket slotted panel with cable notch.FCStd  | 0   | 2   | 0   | 0   | 0   | N/A        |
| 4-4                         | Enclosure middle U bracket slotted panel.FCStd                   | 0   | 1   | 0   | 0   | 0   | N/A        |
| 4-5                         | Enclosure ends right angle bracket.FCStd                         | 0   | 4   | 0   | 0   | 0   | N/A        |
| 4-6                         | Enclosure middle T bracket.FCStd                                 | 0   | 2   | 0   | 0   | 0   | Preferable |
| 4-7                         | Enclosure middle H bracket.FCStd                                 | 0   | 1   | 0   | 0   | 0   | N/A        |
| 4-8                         | Actuator pin retainer plate.FCStd                                | 0   | 2   | 0   | 0   | 0   | N/A        |
| 4-9                         | Range pin retainer plate all pin locations.FCStd                 | 0   | 1   | 0   | 0   | 0   | N/A        |
| 4-10                        | Range pin retainer plate single pin location.FCStd               | 0   | 1   | 0   | 0   | 0   | N/A        |
| 4-11                        | Inner tube clamp plate to jaw.FCStd                              | 0   | 2   | 0   | 0   | 0   | N/A        |
| 4-12                        | Inner tube clamp plate to base.FCStd                             | 0   | 2   | 0   | 0   | 0   | N/A        |
| 4-13                        | Flexible coolant pipe mount for LEDs.FCStd                       | 0   | 4   | 0   | 0   | 0   | N/A        |
| 8-1                         | Side mounting plate.FCStd                                        | 5   | 0   | 2   | 0   | 0   | Preferable |
| 8-2                         | Flexture end plate support.FCStd                                 | 0   | 0   | 2   | 0   | 0   | Preferable |
| 8-3                         | Front back feet plates.FCStd                                     | 0   | 0   | 2   | 0   | 0   | Preferable |
| 8-4                         | Left right feet plate.FCStd                                      | 0   | 0   | 1   | 0   | 0   | N/A        |
| 8-5                         | Lever arm FEA.FCStd                                              | 0   | 0   | 2   | 0   | 0   | Required   |
| 8-6 and 12-7                | Stack pivot arm FEA.FCStd                                        | 0   | 0   | 2   | 1   | 0   | Required   |
| 8-7                         | Coupling plate.FCStd                                             | 5   | 0   | 1   | 0   | 0   | N/A        |
| 8-8                         | Actuator adaptor FEA.FCStd                                       | 0   | 0   | 2   | 0   | 0   | Preferable |
| 8-9                         | Tapped plate for slider rail mounting.FCStd                      | 28  | 0   | 1   | 0   | 0   | N/A        |
| 8-10 and 12-4               | Stack actuator location plate spacer 8-12-8.FCStd                | 0   | 0   | 2   | 1   | 0   | N/A        |
| 8-11                        | Actuator location plate.FCStd                                    | 0   | 0   | 2   | 0   | 0   | N/A        |
| 8-12                        | Gas strut coupling adapter non slotted.FCStd                     | 1   | 0   | 2   | 0   | 0   | N/A        |
| 8-13                        | Gas strut coupling adapter slotted.FCStd                         | 1   | 0   | 2   | 0   | 0   | N/A        |
| 8-14 and 12-3               | Stack 8-12-8 spacer.FCStd                                        | 0   | 0   | 10  | 5   | 0   | N/A        |
| 8-15                        | Steel tube centering plate.FCStd                                 | 0   | 0   | 2   | 0   | 0   | N/A        |
| 8-16                        | Flexible coolant pipe mount for LEDs spacer.FCStd                | 0   | 0   | 4   | 0   | 0   | N/A        |
| 8-17                        | Interlock microswitch bracket.FCStd                              | 4   | 0   | 4   | 0   | 0   | N/A        |
| 8-18                        | Diagonal brace strut to side panels.FCStd                        | 0   | 0   | 2   | 0   | 0   | Preferable |
| 8-19                        | Spanner.FCStd                                                    | 0   | 0   | 1   | 0   | 0   | N/A        |
| 12-1                        | Camera spacer plate.FCStd                                        | 0   | 0   | 0   | 2   | 0   | N/A        |
| 12-2                        | Spacer for diagonal brace.FCStd                                  | 0   | 0   | 0   | 2   | 0   | N/A        |
| 12-5                        | Camera mount plate.FCStd                                         | 0   | 0   | 0   | 2   | 0   | N/A        |
| 12-6                        | Installation preload tool.FCStd                                  | 0   | 0   | 0   | 1   | 0   | N/A        |
| 25-1                        | Center steady for compression tests.FCStd                        | 2   | 0   | 0   | 0   | 1   | N/A        |
| 25-2                        | Tabbed end plate FEA.FCStd                                       | 2   | 0   | 0   | 0   | 1   | N/A        |
| 25-3                        | DYLF-102 mounting plate.FCStd                                    | 17  | 0   | 0   | 0   | 1   | N/A        |
| 25-4                        | Size adaptor blank low load - limited thread.FCStd               | 1   | 0   | 0   | 0   | 5   | N/A        |
| 25-5                        | Clamp top.FCStd                                                  | 1   | 0   | 0   | 0   | 2   | N/A        |
| 25-6                        | Clamp base.FCStd                                                 | 0   | 0   | 0   | 0   | 2   | N/A        |
| 25-7                        | Clamp roller halves.FCStd                                        | 0   | 0   | 0   | 0   | 4   | N/A        |
| 25-8                        | Clamp jaw.FCStd                                                  | 2   | 0   | 0   | 0   | 2   | N/A        |

..................... Note file names need updating in the case of revised files


# Ordering of machined steel "coupling block"

To build this instrument, one machined part is required that is beyond the scope achievable with a drill press and associated skills: the steel "coupling block". This will need to be commissioned from a suitable small scale engineering company. This block transfers force from the threaded bar attached to the moving clamp / fixture to the lever assembly via a 30mm pin through the block. The block is constrained to a linear motion by the "coupling plate" / sliding carriages to which the bottom of the block is attached.

This part is specified in the PDF file at ????, a image of which is shown below. The CAD file is at ?????

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/Coupling%20block%20mechanical%20drawing%20V1.png" alt="Image of coupling block mechanical drawing PDF" max-height="700px"/>
</p>

When a machinist is working on a part in a milling vice, there is usually one main face from which other faces and features have been referenced / made square. For this part, this face is, generally speaking, the bottom face where the threaded mounting holes are located. The verbatim attempts to give an appreciation of this - perhaps the diagram could be improved in the future, e.g. with quantified tolerances.

The three alignment aspects noted are:
- The axis of the M16 hole must intersect with the axis of the 30mm hole as a deviation would cause a force which attempts to rotate (pitch) the coupling block. Essentially, the M16 hole is 62mm from the base, with the 30mm hole +/- a small error from the final location of the M16 hole, assuming the part is square, as opposed to both holes being specified at 62mm +/- some error from the base.
- The axis of the M16 hole should be perpendicular to the axis of the 30mm hole, as opposed to either being relative to exterior faces of the block, else poor alignment of the 30mm pin to the lever arms will result when the clamp is properly aligned down the instrument axis. In any case, there is room in several parts to adjust the rotational alignment of the coupling block.
- The parallelism of the M16 and 30mm hole axes is most important relative to the lower face of the coupling block. An error in the former would pitch the moving clamp up or down, and error in the latter would create poor alignment of the 30mm pin to the lever arms.

The reality is that a skilled professional engineering company would probably achieve results that would enable a functioning instrument without any particular special considerations, but either a revision of this description or proper tolerancing in the future would be recommended.

..... Before this block is ordered, see the section on how the choice of the M16 thread system relates to the load cell sourced, and the consequences if the high load rated load cell you source for your instrument has a different thread system. Also see the recommendation re producing square ends on the steel spacer tubes later.

# Cutting of aluminium rail, steel box tube, and threaded bar sections to length. Tapping of aluminium rail sections.

The extruded aluminium "2020" rail ordered will need sawing into lengths for construction of the guard frame, together with ends of certain lengths requiring threading (tapping) to M6. Studs of specific lengths need sawing from the M12 and M16x1.5 threaded bar ordered. The 100mm steel box tube may well be supplied in excess of the 1500mm length requested (the section for the prototype was delivered at 1600mm) and can optionally be cut to the design length.

Assuming extruded aluminium rail was ordered in 2m lengths and threaded bar in 1m lengths, the following table specifies optimised cutting from the supplied lengths:

| Stock section        | Lengths to cut      | Holes to tap to M6 | Purpose                                                  |              
| :-:                  | :-:                 | :-:                | :-:                                                      |
| Rail 1               | 3x 610mm            | None               | Vertical strut                                           | 
|                      | 1x 116mm            | None               | Long "retainer" for slotted in enclosure panels          |
|                      | Remaining < 54mm    | One end            | Mounting stubs for left/right rubber feet (~50mm)        |
| Rail 2               | 3x 610mm            | None               | Vertical strut                                           |
|                      | 1x 116mm            | None               | Long "retainer" for slotted in panels                    |
|                      | Remaining < 54mm    | One end            | Mounting stubs for left/right rubber feet (~50mm)        |
| Rail 3               | 2x 610mm            | None               | Vertical struts                                          |
|                      | 1x 612mm            | None               | Camera rail onto which cameras mount                     |
|                      | 1x 116mm            | None               | Long "retainer" for slotted in enclosure panels          |
|                      | Remaining < 52mm    | (scrap)            | (scrap)                                                  |
| Rail 4               | 1x 1550mm           | Both ends          | Main rail running length of frame                        |
|                      | 3x 116mm            | Both ends          | Ties / rubber feet mounts between front back feet plates |
|                      | Remaining <102mm    | Both ends          | Short "retainer" for slotted in enclosure panels         |
| Rail 5               | 1x 1550mm           | Both ends          | Main rail running length of frame                        |
|                      | Remaining <450mm    | (spare)            | (spare)                                                  |
| Rail 6               | 1x 1550mm           | Both ends          | Main rail running length of frame                        |
|                      | Remaining <450mm    | (spare)            | (spare)                                                  |
| Rail 7               | 1x 1550mm           | Both ends          | Main rail running length of frame                        |
|                      | Remaining <450mm    | (spare)            | (spare)                                                  |
| Remaining rails      | (spare)             | (spare)            | (spare)                                                  |
| M12 threaded rod 1   | 6x 154mm            | N/A                | Studs running through the full width of the instrument   |
|                      | 1x 57mm             | N/A                | Pivot arm "short" tie studs                              |
| M12 threaded rod 2   | 6x 74mm             | N/A                | Pivot arm "long" tie studs, lever arm tie studs without pin retainer plates    |
|                      | 2x 57mm             | N/A                | Pivot arm "short" tie studs                              |
|                      | 2x 110mm            | N/A                | Lever arm tie studs with pin retainer plates             |
| M16x1.5 threaded rod |                     |                    | TO ADD RECOMMENDED CUTTING LENGTHS FOR CLAMPS ETC        |

The final lengths of the two left right feet sections and the "short retainer" are dictated by the width of the cut produced by the saw blade and will be less than 52 and 102mm respectively. The left right feet sections are "stubs" onto which rubber feet attach and their length is not critical. For the short retainer, the length is dictated by the separation between the two side plates when mounted to the box tube. From the remaining spare rail sections (and from an appropriate section appropriate given future developments re electronics mounting provisions) a small extra piece should be cut to pad the short retainer up to a total length of ~100mm.

Sawing of these items can be performed by hand, but if you have access to a powered hacksaw or bandsaw, use of them is recommended - not only are they  much faster, but with proper setup accurate square cuts can be easily achieved. The photos below illustrate this process - the notes here should be adapted to your equipment. Responsible technical staff should also be consulted as appropriate on machine operation.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/Bandsawing%20photos%20tiled.jpg" alt="Photos detailing bandsawing" max-height="700px"/>
</p>

Some tips about the sawing process include:
- Ensure that, in the case of a saw like the one shown, that both the front and rear vice jaws are set perpendicular to the saw blade, and similarly that they uniformly grip a workpiece. They may have been moved/realigned by a previous user.
- Ensure that when holding long workpieces such as the aluminium rail and threaded bar that they are set flat in the bottom of the vice jaws. Separate supports may be available, however the floor may be uneven and without packing/adjustment (as visible in photo A and C) a non-square cut may result.
- Test cuts to check squareness are strongly recommended. Squareness of the ends of the box tube is not especially critical, however squareness does make alignment of the side plates to it later on easier. It may be necessary, in addition to adjusting the jaws to be perpendicular to the saw blade, to tilt the tube to attain a square cut in both directions.
- Vice jaws should be kept clean in between interchanging workpieces
- End stops are useful for repeated cut lengths (photo B). For pieces longer than the settable end stop range, one specific previously cut piece can be used to set the cut length of successive pieces, being careful to avoid burrs that would change the length (as used to set up the case in photo A).
- It may be deemed reasonable to carefully hold the end of the threaded bar in photo B whilst cutting to mitigate vibration / chatter.
- The box tube will have a seam down one face (photo D). This will be positioned to the rear of the instrument during build, and should be placed upwards in the saw vice to minimise rocking of the workpiece. The left-right symmetry of the box tube, which helps most with the build process, is illustrated by the set square.
- Be aware that cutting fluid will run down the length of the box tube (if used) and a bucket should be placed at the far end during cutting (photo C).

Rails that require their ends tapping can be performed easily with a simple hand tap, so long as rail with an appropriate central hole size has been purchased. Use of the second tap in a series is sufficient to perform this in one operation. Holes should be tapped to the maximum length of the tap, and as per standard practice a light oil used and the tap flutes periodically cleaned of chips.

# Perspex laser cut parts

For this V1 instrument, a small number of laser cut plastic parts are required. This list would be added to in a new version of instrument, or revised to 3D printing as appropriate, instrument guards and an enclosure for the control electronics / raspberry Pi are designed. Some of these parts are mounting brackets, some are templates to assist with drilling operations.

| Reference number | FreeCAD source file | Number | Purpose |
| :-:              |:-:                  | :-:    | :-:     |
TO FILL IN TABLE



# Drilling and finishing of laser cut steel parts (+ other minor operations)

With the laser cut parts supplied and the box tube optionally trimmed to the design length, a series of manual operations are required. These cover for example:
- Drilling the laser cut pilot holes for the 30mm pins out to their final size, which ensures smoother holes with a much higher diameter and alignment accuracy than that attainable by laser cutting
- Drilling a variety of smaller holes, and subsequently tapping a large number of them
- A variety of other operations, including countersinking, counterboring, and producing the conical pockets for the ball bearings in the sample clamps
- Additionally detailed are the holes that need drilling in the screened box for the load cell amplifiers

To perform these operations, access to a certain amount of tooling is assumed which is typical of a university workshop or modestly equipped home shop. More unusual tooling is listed previously in the bill of materials. Access to a good quality drill press and/or "mini-mill" is required, with low speed ranges for drilling the 30mm holes and suitable provisions to support long items such as the side panels and box tube. 

The videos in this section span both a home and university workshop, and were taken live during construction of the prototype instrument. The clutter of the former is not a reflection on Materiom or the University Of Sheffield. Occasionally improvements to the operations being performed are detailed, or additional made notes about a previous video.

The first part to be prepared is the "coupling plate" (8-7). This part needs a number of holes drilling/tapping, as well as other holes counterboring. First, the tapped holes will be produced, as indicated by the etched targets on the plate: four holes at M8 which are located towards the corners of the plate (gas strut attachment points) and a fifth at M5 towards the centre of the plate (linear scale attachment point). 

These five holes need initially centre punching, and preferably, lightly drilling with a hand drill to give a good dimple using which the part may be pulled into alignment to drill the initial holes. The video below using the M8 holes as an example details how to subsequently drill and hand tap these holes using a drill/mill to guide the tap in:

[![Link to video on Youtube](http://i3.ytimg.com/vi/dl5rtH5fo8g/hqdefault.jpg)](http://www.youtube.com/watch?v=dl5rtH5fo8g)

Once this has been performed, counterbored holes need to be produced for the 16 holes which mount the linear rail sliding carriages. These are visible as four identical rectangular groups of four holes on the plate. Counterboring these holes enables the heads of the cap head screws which will be used to be sat below the level of the plate surface.

A "end mill" is shown in the video being used to achieve this. A "slot drill" would also work equivalently. The difference between the two is that an end mill cannot cut at the centre of the cutter, and thus cannot plunge into a work piece without a pre-drilled hole.

[![Link to video on Youtube](http://i3.ytimg.com/vi/4__XVBZI_BU/hqdefault.jpg)](http://www.youtube.com/watch?v=4__XVBZI_BU)

Once these steps are finished, basic clean-up of the plate is described in this video: 

[![Link to video on Youtube](http://i3.ytimg.com/vi/o-b3tjnqOGw/hqdefault.jpg)](http://www.youtube.com/watch?v=o-b3tjnqOGw)

Once this component is finished, the next step is producing the tapped holes in the plate used to mount the linear slide rails - part (8-9).

The holes, shown by the etch marks on this plate, need to be initially drilled and subsequently tapped to a M5 thread to attach the rails with. During the prototype build, simple punching and drilling of these holes was found to be generally inadequate given the 0.5mm misalignment tolerance offered by the 6mm holes through the linear rails, and as a result the following process is instead recommended (a visual summary of an equivalent process is provided in the load cell mounting plate video later):

- Visually align a linear rail to the etch targets and g-clamp in place using suitable soft materials between the g-clamp and the linear rail. The clamps should be positioned to offer enough clearance to get the end holes of the rails onto a drill table and under the drill axis.
- Using a 6mm drill bit (i.e. same size as holes in the rails), use this to align one of the holes at the end of the rails to the drill and clamp the overall assembly in place on the drill table. "Dimple" this hole with the 6mm drill.
- Leaving the rail and the overall assembly clamped in place, change to a 4.2mm drill bit (the tapping size for M5 thread) and successively drill and then tap this hole to a M5 thread.
- Using suitable temporary M5 screws that are sufficiently short as to not protrude through the bottom of the work piece, bolt the rail in place using the threaded hole just produced.
- Repeat these steps for a similar hole at the other end of rail, and if possible one in the centre of rail also. Once 2~3 holes are bolted in place, remove the clamps holding the rail to the plate.

For the previous part, hand tapping was introduced. For this part however, there is a large number of holes to be tapped and hand tapping would be time consuming. An inexpensive method of power tapping is described in the video below, which may instead be used in place of the hand tap and spring guide previously. Machine taps are also introduced in this video (spiral point / flute): to clarify the video, a spiral point tap pushes chippings in front of the tap, and is best suited for through holes. A spiral flute tap pulls chips/streamers back along the tap, making it best suited for blind holes.

[![Link to video on Youtube](http://i3.ytimg.com/vi/X52MUNTvpIQ/hqdefault.jpg)](http://www.youtube.com/watch?v=X52MUNTvpIQ)

- Repeat this process to create the remainder of the holes on the linear rail.
- Repeat this process for the second linear rail, checking with calipers that when it is initially aligned and clamped into place that a gap of ????? exists between the rails.
- Whilst the rails are being worked with / in a non-clean state (it is important the rails are clean when the ball bearing carriages are later fitted), it is strongly recommended to grind a enhanced shallow "lead-in" chamfer on at least one end of each rail to guide the balls onto the contact surfaces. Misalignment when the carriages are slid onto the rail combined with a relatively sharp end as supplied can cause substantial difficulty when fitting them in the build process later. This can be readily performed with a Dremel or similar tool.
- Once completed, remove and clean the linear rails of swarf and chippings (including inside the mounting holes) and keep them away from detritus. Deburr all holes produced on the plate.

This process will provide excellent alignment of the two sets of holes relative to each other and ensures that the mounting holes are cited in the centre of available rail alignment play from their design locations. Whilst the sequence above requires a lot of tool changing, it benefits from the improved accuracy of not requiring alignment of each hole onto a drill bit/tap at each stage.

After this, we now move onto preparing to drill and drilling the 30mm holes in the lever plates (8-5) and pivot arm (8-6 and 12-7). Additional information is included in the latter videos of this set of six, which should be consulted.

Both the pair of plates that constitute the lever arms and the set of three plates that form the pivot arm are bolted together before being drilled through in one operation, producing precisely aligned holes between all the plates. Given the bow in the plates and the mirroring performed in the CAD layouts, there is a preference to the arrangement of the stacks. This is detailed in the video below (taken after completing the lever arms and prior to drilling the pivot arms). The 12mm pivot arm plate is sandwiched between the two 8mm plates.

The bolted together pair of lever arms will be ultimately disassembled, but once drilled, the pivot arm should never be disassembled. It is shown with temporary bolts in the videos below - later these will be replaced one by one with the final studs used in the instrument design.

[![Link to video on Youtube](http://i3.ytimg.com/vi/eBU3dhqw1oU/hqdefault.jpg)](http://www.youtube.com/watch?v=eBU3dhqw1oU)

The video below now details approximate alignment and assembly of the pair of plates for the lever arms, the same process applying for the three plates of the pivot arm.

[![Link to video on Youtube](http://i3.ytimg.com/vi/zpzaHgMYmG0/hqdefault.jpg)](http://www.youtube.com/watch?v=zpzaHgMYmG0)

Setup and drilling of one of the 30mm holes in the lever arm plate stack is now recorded in full in the video below. Drill presses are used for 30mm holes in a later video.

[![Link to video on Youtube](http://i3.ytimg.com/vi/f-8UMz2MLos/hqdefault.jpg)](http://www.youtube.com/watch?v=f-8UMz2MLos)

Deburring and clean up of the lever plates is now detailed in the video below, introducing the use of a "deburring" tool:

[![Link to video on Youtube](http://i3.ytimg.com/vi/cJGMK54Cuy4/hqdefault.jpg)](http://www.youtube.com/watch?v=cJGMK54Cuy4)

The following video details minor improvements to the drilling technique, now being applied to drill one of the holes in the pivot arm plate stack:

[![Link to video on Youtube](http://i3.ytimg.com/vi/hJ1FYqO0qGc/hqdefault.jpg)](http://www.youtube.com/watch?v=hJ1FYqO0qGc)

This final video details alternative (improved) ways which the 30mm drill bit could be held. Ideally a morse taper drill bit would be used, but as the video describes, the tapers of 30mm morse taper bits do not appear to match typical drill presses. A morse taper drill will however be introduced in a later video, and the change over procedure described as part of creating the M16 tapped holes. This video also suggests/recommends the use of an ER collet in preference to a drill chuck if available.

[![Link to video on Youtube](http://i3.ytimg.com/vi/AEEbqDg1JNM/hqdefault.jpg)](http://www.youtube.com/watch?v=AEEbqDg1JNM)


### DELETE THIS SECTION

A few smaller tasks are now performed, before major work on preparing the central box tube starts. The first video below details a few minor operations on fittings sourced for the aluminium rail. As shown in step 11 of the aluminium frame assembly later, these threaded holes will be used with threaded studs fitted. Saw threaded sections from e.g. 2x M5x25mm cap screws of lengths of about 15mm, clean the tapped holes just produced with solvent, and glue these studs in place with e.g. superglue. Leave to set.

[![Link to video on Youtube](http://i3.ytimg.com/vi/xi1NaU19Ua4/hqdefault.jpg)](http://www.youtube.com/watch?v=xi1NaU19Ua4)

### DELETE THIS SECTION

A few smaller operations are now useful to perform. Firstly, with regards the M5 wing nuts purchased, if the lobes are wider than 19mm, they will need filing down to this size as they will be used on 20mm wide aluminium rail sections later where one face may be restricted by a future enclosure panel. Perform this on all wing nuts, except for four of the nuts. Such modified wing nuts can be seen in step ??? of the aluminium rail frame assembly later. Secondly, all the holes of the four "2040" right angle aluminium brackets need drilling out to 5mm, and on two of them (see step ??? of the aluminium rail frame assembly) cut-outs will be needed on opposing (not identical!) locations. 

Further to this, a few of the smaller laser cut steel parts used on the frame require operations performing on them. One of the "H brackets" of the frame (4-3) requires two holes countersinking on it (as noted in the video), the mounting tabs for the gas struts (8-12 and 8-13) require their tapped holes to be produced, and the microswitch mounting brackets (8-17) require two holes to be tapped and two holes to be drilled on each bracket. These are summarised in the photos below. Two microswitch brackets of the four cut are shown. If in the future a top and bottom door is used on one side of the instrument with fixed panels on the opposite side, two brackets will be needed. If top and bottom doors are used on both sides of the instrument, four brackets will be needed. In addition to this, any burs on the spacers (8-14 and 12-3) if present should be be filed off.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/Small%20operations.jpg" alt="Operations on small parts" max-height="700px"/>
</p>

The following two videos detail fitting of the 30mm pin through the coupling block. This was done with a hammer, a hydraulic press if available would be a better approach.

[![Link to video on Youtube](http://i3.ytimg.com/vi/9DA0cT6YC6U/hqdefault.jpg)](http://www.youtube.com/watch?v=9DA0cT6YC6U)

[![Link to video on Youtube](http://i3.ytimg.com/vi/w64HXTRnMsY/hqdefault.jpg)](http://www.youtube.com/watch?v=w64HXTRnMsY)

Part preparation now moves onto the main instrument frame including the side plates and box tube. First, the video below details drilling the 30mm holes through side plates. As part of this, it shows the setup used to support the long work pieces as well as some familiarisation with the drill presses including table alignment changing speed.

[![Link to video on Youtube](http://i3.ytimg.com/vi/MMPYUWFrUDc/hqdefault.jpg)](http://www.youtube.com/watch?v=MMPYUWFrUDc)

Following this, the next step is to use the side plates as templates to drill the matching bolt holes for them into the sides of the box tube. Alignment of the plates relative to the box tube / each other is quite challenging and critical thought is needed as to assumptions and potential sources of error. This is explored/detailed in the video below, and drilling is completed in the second video:

[![Link to video on Youtube](http://i3.ytimg.com/vi/Us68Ejt9ETo/hqdefault.jpg)](http://www.youtube.com/watch?v=Us68Ejt9ETo)

[![Link to video on Youtube](http://i3.ytimg.com/vi/hyOrstDOZvc/hqdefault.jpg)](http://www.youtube.com/watch?v=hyOrstDOZvc)

The next video produces another array of holes required on the box tube - the clearance holes required for mounting the linear rails. The video details that ideally the tapped mounting plate would have been used as a template when all the holes had been drilled out to 4.2mm, but prior to tapping. This is only a passing preference and is not compatible with the dimple-4.2mm-tap on each hole described in this document earlier. Because threaded holes are being used as guides, use care to not damage the already tapped threads with the drill bit it is being used to guide.

[![Link to video on Youtube](http://i3.ytimg.com/vi/HAViLC8nbpE/hqdefault.jpg)](http://www.youtube.com/watch?v=HAViLC8nbpE)

Finally three additional holes are required in the box tube for the left right feet plate and for a storage location for long instrument specific tools:

[![Link to video on Youtube](http://i3.ytimg.com/vi/h_KR05LLOwA/hqdefault.jpg)](http://www.youtube.com/watch?v=h_KR05LLOwA)

The video below now provides a summary of operations conducted on the side plates, including additionally describing drilling all the laser cut 13mm holes through with a drill bit and countersinking / tapping specific holes on the plates. The video details 6 etched holes for tapping, and how one hole that was originally intended to be tapped was instead drilled as a conventional nut and bolt is adequate for the diagonal strut that it attaches. This has since been revised on the CAD files on this guide to a standard laser cut hole.

[![Link to video on Youtube](http://i3.ytimg.com/vi/SAIw0fc52og/hqdefault.jpg)](http://www.youtube.com/watch?v=SAIw0fc52og)

Work now proceeds onto smaller components of the instrument. The three videos below first cover preparation of the large load cell mounting plate, the "centre steady" and the "tabbed end plate".

The first video summarises how the M5 holes to mount the load cell were created (the same process that should be followed for the linear rail mounting plate), and visually shows the subsequent sequence of creating the M16 centre hole, together with tool changeover to a morse taper drill. The second video finishes off the tapping of the M16 hole. The third video adds requires holes and threads on the centre steady and tabbed end plate, together with the countersinks of the associated rings used to centre the spacer tubes and an important note about the large load cell mounting plate.

********** Note that the centre steady and tabbed end plate, along with the associated centring rings, are shown in the video with 16mm holes and ??? diameter countersink screws. These have been revised in the CAD files to be 20mm holes, and the locations/size of the countersink screws adjusted accordingly. This is to allow a small degree of alignment adjustment of the fixed clamp to better match that of the moving clamp, as part of the clamp setup procedure.

Furthermore, the compression platterns included in the 25mm cutting file have been added since the prototype instrument was built. The process for threading and tapping these should follow that used for the load cell mounting place, except a blind hole should be drilled/threaded, rather than a through hole.

[![Link to video on Youtube](http://i3.ytimg.com/vi/9S-EmsyDXFE/hqdefault.jpg)](http://www.youtube.com/watch?v=9S-EmsyDXFE)

[![Link to video on Youtube](http://i3.ytimg.com/vi/9Wm5EpNzl4E/hqdefault.jpg)](http://www.youtube.com/watch?v=9Wm5EpNzl4E)

[![Link to video on Youtube](http://i3.ytimg.com/vi/cS8RyLSZ4_w/hqdefault.jpg)](http://www.youtube.com/watch?v=cS8RyLSZ4_w)

The video below then shows how the adaptors are prepared to convert between thread systems - e.g to enable the use of lower capacity load cells with the M16 threaded bar (the primary mounting system for the instrument) and/or clamps fitted with e.g. the M16 thread.

[![Link to video on Youtube](http://i3.ytimg.com/vi/Jo-w_a8nX4A/hqdefault.jpg)](http://www.youtube.com/watch?v=Jo-w_a8nX4A)

Work then moves onto preparing parts for the "polymer clamps". The first video details marking out of parts (also useful for the centre steady just completed) and describes how a number of holes have already been created. The issue with the "apex" of the clamp top halves when sat in the vice jaws has been corrected in the CAD files provided here. The second video shows more detail of cutting the slotted holes with the aid of a milling cutter. The issues with apparent hardening may be compounded in the video if the cutter in use was not appreciably sharp. Here, the cutter was mounted in an ER collect, but a drill chuck may suffice providing it was sufficiently tightened up to avoid slippage. The third video details how the clamp roller halves were supported in a vice for drilling/tapping. The fourth video details how the ball bearing conical recesses are created, with the same procedure being used on the clamp top halves as the floating jaws. The modified hole depth detailed in the video relative to the CAD drawings have been updated in the CAD files. The fifth video details methods to apply a flat or patterned surface to the clamp jaw mating faces, as well as noting operations to finish off the floating clamp jaws, with noticeable  hardening issues being experienced again when a initially potentially blunt fly cutter was attempted to be used. The last video shows how the clamp bases were set up for drilling and tapping of the M16 holes, with tapping of the hole proceeding as performed for the load cell mounting plate previously.

[![Link to video on Youtube](http://i3.ytimg.com/vi/8vYOhp_HqtQ/hqdefault.jpg)](http://www.youtube.com/watch?v=8vYOhp_HqtQ)

[![Link to video on Youtube](http://i3.ytimg.com/vi/c-ktT9rTlAs/hqdefault.jpg)](http://www.youtube.com/watch?v=c-ktT9rTlAs)

[![Link to video on Youtube](http://i3.ytimg.com/vi/lXABsbRKo4I/hqdefault.jpg)](http://www.youtube.com/watch?v=lXABsbRKo4I)

[![Link to video on Youtube](http://i3.ytimg.com/vi/4h98Ij86uYQ/hqdefault.jpg)](http://www.youtube.com/watch?v=4h98Ij86uYQ)

[![Link to video on Youtube](http://i3.ytimg.com/vi/lY-ctPC_BVg/hqdefault.jpg)](http://www.youtube.com/watch?v=lY-ctPC_BVg)

[![Link to video on Youtube](http://i3.ytimg.com/vi/zdEmkqkpkDc/hqdefault.jpg)](http://www.youtube.com/watch?v=zdEmkqkpkDc)

The last three videos detail the features required on the amplifier box, created with the aid of laser cut perspex templates. The first video drills holes in the bottom of the box and pilot drills the holes for the DIN sockets. The second video describes the use of step drills to drill the holes for the din sockets. The third video details the slots required for the ribbon cable. In addition to the operations described here, notches will also need filing into the holes for the DIN sockets to accommodate the locking tabs on the DIN plugs.

[![Link to video on Youtube](http://i3.ytimg.com/vi/p2BN07DPkNE/hqdefault.jpg)](http://www.youtube.com/watch?v=p2BN07DPkNE)

[![Link to video on Youtube](http://i3.ytimg.com/vi/8UN6rfrZKHs/hqdefault.jpg)](http://www.youtube.com/watch?v=8UN6rfrZKHs)

[![Link to video on Youtube](http://i3.ytimg.com/vi/tnExhQRo59k/hqdefault.jpg)](http://www.youtube.com/watch?v=tnExhQRo59k)

# Fabrication of bracket for linear scale

In order to mount the linear scale to the instrument, a folded aluminium bracket is required with a number of holes drilled in it. This bracket is made from 2mm aluminium sheet, which can be readily folded with either a dedicated bending machine (photo A below) or judicious use of a bench vice, with support and fold locations indicated in the drawing. Here, the former was available, along with a sheet metal shear (photo B) and thus were used to fabricate the bracket. This bracket "slings" between the two side panels of the instrument, running underneath the gas struts and linear scale and thus permitting access to the gas struts (photo F). The 8mm holes (oversize) mount the bracket to 6mm holes on the sides of the instrument. The 4mm holes (oversize) mount the linear scale carriage.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/mechanical%20part%20prep/Linear%20scale%20bracket%20tiled.jpg" alt="Photos detailing linear scale support bracket fabrication" max-height="700px"/>
</p>

A few dimensions may require updating depending on some of your components. The 101mm dimension in the drawing corresponds to the width between the facing edges of the side panels, which may vary slightly depending on the exact size of your box tube (as the prototype box tube was >100mm). The 9x40mm array of 4mm holes is dictated by the hole pattern and size of holes on the bottom of your linear scale carriage purchased, which may vary from scale to scale. 

Fabrication of this bracket is best performed by:
- Marking out the basic rectangle of aluminium plate required and cutting to size (e.g. 165x80mm)
- Marking the two fold lines and performing the folds
- Marking the locations of the 4 holes for mounting the linear slider carriage relative to the straight ends and folded sides of the bracket (e.g. using a height gauge and surface plate, if available), ensuring the correct 9mm/40mm hole spacings are produced. Drill the 4mm holes by supporting the folded plate on a piece of timber (photo C).
- Mark the locations of the 8mm holes in a similar manner, and drill these holes using a hand/battery operated drill with the plate slung over a bench edge (photo D), first with a pilot sized drill bit, then the 8mm drill bit / step drill bit used previously on the amplifier box.

When assembled, the outside width of this bracket will be ~2mm narrower than the gap between the side panels - bending the sides of the bracket out slightly from 90 degrees thus provides a small amount of lateral flex if the scale is not exactly aligned at all points along the scale axis. 29mm is the theoretical height from the upper surface of the coupling plate to the centres of the 6mm holes on the instrument side panels. The 27mm height location of the 8mm holes permits 2mm of clearance for screw heads used to attach the linear scale carriage (3mm countersink screws sawn to length, with 4mm washers, photo E).


*** reasons for M16 thread system

To detail via videos uploaded.

Mechanical – custom designed component files
Mechanical – additional modelling and assembly files

# Painting of parts

# FEA Notes
FEA Simulations were performed on the key parts of this instrument during design using a combination of FreeCAD's in-built FEA tool (with Gmsh plugin) for simple parts and exporting assembled structures to Comsol for more complex problems. The former are contained within the CAD files.

The FEA conducted during design was performed to give reasonable estimates of stress loading and indications of problem areas, and is not perfect in terms of mesh refinement/density or, occasionally, boundary conditions. Where practical, simulations were set up with balanced forces applied across faces on a part, and a fixed edge defined at a suitable location that in theory is unloaded, since otherwise using a fixed edge which also carries significant force would distort the elastic deformation and thus stress distributions in that region of the part. Where force is transferred to a hole through a pin, the holes are split into two semicircular halves, orientated relative to the loading direction under analysis, such that a contact force can be applied to the relevant half of the hole. Similarly, faces of pins are split in into two semicircular halves. Where bolted together plates were simulated (the side mounting plates, tabbed end plate and tabbed end plate opposing plate in Comsol), small gaps were added between the parts except for an arbitrary region around the clamping bolts in an attempt to better represent the transfer and sharing of stress from one part to another.

The following are notes on the FEA simulations:
- Long reach spanner FEA
    - Crude fixed constraint used to anchor one end of the spanner. 
    - Application of 100N along the ~1m spanner length ( > maximum recommended torque for the 12mm 8.8 grade bolts used) suggests stresses around 165MPa and that the slender spanner profile is thus suitable.
- Lever arm FEA
    - A X/Y force balance was set up with the lever in mid-travel position shown in the CAD sketch (range pin perpendicularly above coupling block pin relative to instrument axis), using the 40mm range pin location and based on half of the actuator force of 4000N being applied to this plate. Balancing the Y forces from the actuator and pivot suggested a pivot hole loading of 13376.8N (i.e. total pivot load of 26.7kN) and a coupling block pin hole loading of 11596.5N (i.e. total sample load of 23.2kN). 
    - Unfortunately, for an undetermined reason at the time of writing, stresses on the simulated lever plate did not appear to be fully balanced, and thus force constraints were applied to the pivot/coupling block pin holes and instead a fixed constraint applied to the actuator pin hole (stresses being likely inconsequential here)
    - Ignoring the stresses at the actuator pin hole, stresses near the two loaded 30mm pin holes are around 100MPa. Whilst these stresses will change depending on the lever angle, these values suggested these plates are easily suitable for the intended loads.
- Tabbed end plate FEA
    - Applying a excessive 30kN on a area concentrated at the centre of the plate and opposing forces from the instrument frames produced peak stresses around 195MPa, showing that this part is suitable for loads required.
- Actuator mounting bracket FEA
    - Applying half the actuator force of 4000N at a typical angle to this bracket and applying fixed constraints to the stud bolt holes suggested no issues with stresses in this part (max ~ 80MPa)
- Stack pivot arm FEA
    - Applying 8571N to the two 30mm pin holes at each end of the 8mm thick simulated plate (i.e. a total pivot arm loading of 30kN with the full 28mm plate stack) suggested peak stresses around 185MPa. The high loading case compared to the forces expected from the force balance previously and stress levels produced provides appreciable margin for the highly concentrated forces around the range pin hole of the pivot arm.



***** Comsol used for overall basic simulation of instrument structure and design of mountings for the tabbed end plate










# Info on test protocol sequence: (work in progress to inform software)

When you come to use the instrument, it may have been configured in one of various possible configurations by the previous user - for example, load cell type/rating, load cell position (with the centre steady), grip type, etc. These can be changed to the required configuration ad-hoc by the user with no special protocol.

More significant is 1. the configured travel range (range pin location), and 2. the configuration for a tensile or compression test (gas strut orientation/position). These can only have their configuration manually changed when the instrument is in certain (gas strut pre-load removed) positions. Furthermore, it is important that the range pin is not removed when the gas struts are not installed, as elements of the mechanism will drop against gravity.

The current configuration of the instrument can be established by observing to which frame holes the gas struts have been mounted. Figure ???? shows the configurations. The tensile test hole is appropriate for any range (40/80/120/160mm). The compression test holes are range specific.

Change from compression to tensile test and starting a test:
1. Ensure that no sample is loaded.
2. Press the "compression test home" button. A warning will appear "Warning: the instrument will now move the grips/fixtures as far apart  as possible. Ensure there is sufficient clearance between grips/fixtures/moving elements and that no sample is loaded." Observe the warning message and click OK.
3. When the actuator stops moving, the gas struts will be under no force (this being the location they were installed at by the previous user). Remove both gas struts - two cap screws each, being careful not to drop them in the instrument.
4. Press the "tensile test home" button. A warning will appear "Warning: the instrument will now move the grips/fixtures as close together as possible. Ensure there is sufficient clearance between grips/fixtures/moving elements and that no sample is loaded." The coupling block will end 15mm from the end of linear rails (the same location being shared irrespective of the selected instrument range). Observe the warning message and click OK.
5. Reinstall the gas struts using the tensile test hole on the instrument frame - relative to their previous configuration, flip the struts end-over-end, fitting the non-slotted end of the gas struts to the tapped holes either side of the coupling block, and the slotted ends to the instrument frame.
6. Select the appropriate travel range for your test by loosening and rotating the retaining plate that keeps the range pin captive, and move the range pin to the desired travel range. Use caution - heavy levers and trap hazards. When the range pin is reinserted be sure to replace and re-tighten the retaining plate for the range pin.
7. Ensure the appropriate (tensile) test type is selected in the software. Press start test. A warning message will appear "Warning: the instrument will now re-home (move grips/fixtures as far apart as possible) then move a small distance in the direction of the test prior to loading a sample. Ensure there is sufficient clearance between grips/fixtures/moving elements and that no sample is loaded.". Observe the warning and press OK. This will re-home and move the instrument a small distance in the direction of the test, loading the mechanical elements of the instrument against the gas struts.
8. A second message will appear: "Load a sample into the sample grips/fixtures and check camera imagery/marks as appropriate. Use the manual jog control to manually move the grips if required to load a sample / obtain the correct grip separation. Press OK to start the test". Perform this as instructed, and press OK to start the test.

Step 7 can be proceeded from for performing a new test without configuration changes. Pressing the "tensile test home" button and proceeding from step 6 can be performed for a simple range change. 

BEN: I AM THINKING OF PRE-LOADING BY MOVING AT FULL SPEED FOR A FEW SECONDS AS THIS AVOIDS PROBLEMS IF THE DATUM POSITION IS CHANGED, AND IS A FIXED % OF TOTAL POSSIBLE TEST STRAIN?

GENERAL: SHOULD WE HAVE A GRIP CONTACT (FORCE) ZERO GAUGE LENGTH SETTING PROCESS, OR LEAVE IT TO THE USER TO USE THE MANUAL JOG TO SET IT?

Change from tensile to compression test and starting a test:
1. Ensure that no sample is loaded.
2. Press the "tensile test home" button. A warning will appear "Warning: the instrument will now move the grips/fixtures as close together as possible. Ensure there is sufficient clearance between grips/fixtures/moving elements and that no sample is loaded." This moves the moving fixture/grip as far forward as possible, with the coupling block ending 15mm from the end of the linear rails. Observe the warning message and click OK.
3. When the actuator stops moving, the gas struts will be under no force (this being the location they were installed at for a tensile test previously). 
4. Select the appropriate travel range for your test by loosening and rotating the retaining plate that keeps the range pin captive, and move the range pin to the desired travel range. Use caution - heavy levers and trap hazards. When the range pin is reinserted be sure to replace and re-tighten the retaining plate for the range pin. Note that unlike with the tensile test where the range pin can be subsequently easily moved, this cannot be done with compression tests (see below).
5. Remove both gas struts - two cap screws each, being careful not to drop them in the instrument.
6. Press the "compression test home" button. A warning will appear "Warning: the instrument will now move the grips/fixtures as far apart  as possible. Ensure there is sufficient clearance between grips/fixtures/moving elements and that no sample is loaded." This moves the moving fixture/grip as far backwards as possible on the selected range. Observe the warning message and click OK.
7. Reinstall the gas struts using an appropriate compression test hole on the instrument frame - relative to their previous configuration, flip the struts end-over-end, fitting the non-slotted end of the gas struts to the tapped holes at the far opposite end of the slider plate vs. the coupling block, and the slotted ends to the instrument frame which should align to hole associated with that travel range.
8. Ensure the appropriate (compression) test type is selected in the software. Press start test. A warning message will appear "Warning: the instrument will now re-home (move grips/fixtures as far apart as possible) then move a small distance in the direction of the test prior to loading a sample. Ensure there is sufficient clearance between grips/fixtures/moving elements and that no sample is loaded.". Observe the warning and press OK. This will re-home and move the instrument a small distance in the direction of the test, loading the mechanical elements of the instrument against the gas struts.
9. A second message will appear: "Load a sample into the sample grips/fixtures and check camera imagery/marks as appropriate. Check that the stationary grip/fixture is in an appropriate position relative to the maximum possible instrument travel. Use the manual jog control to manually move the grips if required to load a sample / obtain the correct grip separation. Press OK to start the test". Perform this as instructed, and press OK to start the test. The fixed grip should at least be positioned such that instrument fixture-fixture crash is impossible.

Step 8 can be proceeded from for performing a new test without configuration changes. If a range change is required follow steps 2-5 for the compression - tensile test changeover (just installing one strut on step 5 is sufficient to support the moving parts) and proceed from step 4 in the above for a tensile - compression test. This is because the tensile "tensile test home" position is a specially designed location and range pin setting independent.