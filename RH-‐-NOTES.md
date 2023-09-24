NOTES
Try my code? Arduino: lights cutoff when Pi not active, feed PI parameters for arduino from Pi?

30mm pin generally being driven in with hammer - doors on both sides of instrument vs ring/loop on end of pin? (due to imperfect lever plate allignment and tolerances affecting the precise solved lever geometry?)

Rubber to absorb impact of pivot arm dropping?

Accuracy of actuator mounting plate squareness affecting this?

Labelling gas springs for left right

Linear scale fitting - two m5 washers to space scale, rail nut used on slotted end, bolts pointing outwards on side frames bracket to maximise space for insterting/removing springs
 
Clamp clash on 160mm range with very short studs!

Heavy lead in turned/ground//polished on range pin, grease used

Important warning: only tighten gas springs at limits of travel!!! - Else, the tester may try and pull a gas spring apart

Mount linear scale onto sliding coupling plate assembly before installing lever/pivot arms, etc.

Need:
Photos of dial test indicator, photos of parallels set. Grease nipple dimensions. Photo of linear scale fitted. 

Interlock cables and actuator cable to do. tidy up clamps

washers/loctite/bracket twist for materiom
Protocol to always loosen gas struts on range pin change to avoid stressing the gas springs and accomodate imprecision in lever system (if sometimes allignment is ok), use of hammer/drift to catch pivot arm as it falls.

Bens arduino code has some differences
I2C bytes recieved not making much sense at the moment

Ring buffer for arduino recieved comms?

NOTE REQUIRED RE COMPENSATING FOR GAS STRUT POSITIONS IF FRAME WIDER / NARROWER




CORRECTION TO PCB REQUIRED: On the three crowbar set pots, cut the track joining pins 1-2 and in the case of the LED outputs, reroute trace as shown in photos.

Static discharge precautions – c.f. lab stools

LEDs are constant current controlled: thus, max current may be different for the large COB panels vs LED strips
Note: software needs pre-defined current limits on different LED types, perhaps?)
      
Note; if only Hx711 fitted, bridge the avdd – red pad of the nau7802 with a wire link to provide full 5v?


24V 3A rating

Connector and pinout

Tacho signal: pulses per rev, voltage, what if no tacho present? How to disable in code? How to implement alternative low level control loops?

Don’t think gas strut hole moves presents a problem




-   Incorporation of parallel linear rails ensures precise linear motion of moving grip under tensile or compression tests
Details of nuanced assembly stages, a refresher of basic soldering practice and initial setup/checks of the electronics are included. :warning:
-   Load cell amplifiers are situated in an independent, screened enclosure (as recommended practice) and may be interchanged or upgraded depending on future measurement requirements: enhanced precision, extra ports for strain gauges, etc.