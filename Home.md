<h1 align="center">Materiom - Universal Testing Machine</h1>
<div align="center">
<div>
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/General%20-%20miscellaneous/Front%20page%20image.jpg" width="300" />
</div>
<p style="color:#888">V1 of the Materiom Universal Testing Machine (needs a nicer photo for launch)</p>
</div>

# UTM

Welcome to the Wiki for the open source "UTM" (Universal Testing Machine) developed by Materiom and the University of Sheffield.

This instrument is designed to be built with modest mechanical / electrical knowledge and tooling access, whilst being a highly capable instrument.

Please see the overview below for an appreciation of the instrument, the design rationale and the instrument capabilities.

Note that at the current time of writing, this is a V1 instrument. The instrument design is subject to improvement. Whilst a functioning instrument can be built with the information outlined here, this Wiki details recommended alterations for a V2 instrument.



# Contents

[[1. 1. Overview: instrument features and design rationale|1. 1. Overview: instrument features and design rationale]]

[[2. 1. Mechanical: instrument layout overview (and high level design notes)|2. 1. Mechanical: instrument layout overview (and high level design notes)]]

[[2. 2. Mechanical: online CAD file organisation|2. 2. Mechanical: online CAD file organisation]]

[[2. 3. Mechanical: bill of materials and ordering parts|2. 3. Mechanical: bill of materials and ordering parts]]

[[2. 4. Mechanical: basic part preparation and cutting lists|2. 4. Mechanical: basic part preparation and cutting lists]]

[[2. 5. Mechanical: advanced part preparation (including videos)|2. 5. Mechanical: advanced part preparation (including videos)]]

[[2. 6. Mechanical: step by step build of instrument feet and aluminium frame|2. 6. Mechanical: step by step build of instrument feet and aluminium frame]]

[[2. 7. Mechanical: step by step build of instrument superstructure|2. 7. Mechanical: step by step build of instrument superstructure]]

[[2. 8. Mechanical: step by step build of instrument moving parts|2. 8. Mechanical: step by step build of instrument moving parts]]

[[2. 9. Mechanical: step by step build attachment of aluminium frame and feet, assembly of clamps and load cell components|2. 9. Mechanical: step by step build attachment of aluminium frame and feet, assembly of clamps and load cell components]]

[[2.10. Mechanical: light source and camera mounts|2.10. Mechanical: light source and camera mounts]]

[[2.11. Mechanical: instrument door cover design notes and related parts|2.11. Mechanical: instrument door cover design notes and related parts]]

[[2.12. Mechanical: electronics mounting notes and related prototype parts|2.12. Mechanical: electronics mounting notes and related prototype parts]]

[[2.13. Mechanical: notes for future instrument revisions and potential future accessories|2.13. Mechanical: notes for future instrument revisions and potential future accessories]]

[[2.14. Mechanical: design specific commercial parts and interdependencies|2.14. Mechanical: design specific commercial parts and interdependencies]]

[[2.15. Mechanical: FEA analysis notes|2.15. Mechanical: FEA analysis notes]]

[[3. 1. Electronics: overview|3. 1. Electronics: overview]]

[[3. 2. Electronics: online CAD file organisation and further design notes|3. 2. Electronics: online CAD file organisation and further design notes]]

[[3. 3. Electronics: bill of materials and ordering parts|3. 3. Electronics: bill of materials and ordering parts]]

[[3. 4. Electronics: assembly (overview guide)|3. 4. Electronics: assembly (overview guide)]]

[[3. 5. Electronics: verification and setup|3. 5. Electronics: verification and setup]]

[[3. 6. Electronics: electronics, optical extensiometry and low level Arduino firmware ‐ notes for future instrument revisions and future accessories|3. 6. Electronics: electronics, optical extensiometry and low level Arduino firmware ‐ notes for future instrument revisions and future accessories]]


 


  3. [[Control System| Control-System]]
     1. [[Control software - backend| Control-System#Installation]]
     2. [[Control software - user guide| Control-System#User Guide]]
     3. [[Graphical User Interface - installation| Graphical User Interface#Installation]]
     4. [[Graphical User Interface - user guide| Graphical User Interface#User Guide]]
  4. [[Commissioning and calibrating the UTM| Commissioning-and-Calibration ]]
  5. [[Verification of UTM results| Verification]]

# Safety

BEFORE USING THE UNIVERSAL TESTING MACHINE PLEASE READ AND UNDERSTAND THE FOLLOWING SAFETY GUIDELINES

The Universal Testing machine is designed to test certain mechanical properties of materials. However, it is also capable of causing damage and/or injury to objects or people if not used as intended. The UTM machine is not a commercially available machine and as such does not have the wide range of safety features that such a machine might normally have.


Whilst commissioning or operating the machine is is highly recommended that you use protective eye wear (safety glasses). You may also want to install perspex/acrylic sheets or some other suitable transparent as guarding on all sides of the machine to protect from flying debris from samples. This guarding also helps protect inquisitive users' body parts from potential entrapment between sections of the machine in the grips during testing. 

## Dangers

### Electrical shock

All exposed electrical connections are designed to be 24 VDC or lower (ie 3.3 - 5.0VDC). The 24VDC power supply is supplied by mains electricity (110-220V depending on your country), which carries with it the normal associated risks of electrical shock. Before switching on the UTM it is suggested that you inspect the quality of all cables, to ensure that they are all in good condition and do not have any exposed wires from damage to the external insulation. If damage is detected or even suspected, disconnect the machine from its power suppy and replace the affected cable before the machine is used.

### Entrapment / crush injuries

The UTM is capable of providing up to 20 kN of crushing force depending on the location of force application. UTM v1 moves relatively slowly but it is still possible to put hands/feet/clothing or unintended objects in locations that could results in significant damage to either the person or machine. Please install suitable guarding on the UTM that will protect users from unintentional injuries.

The UTM is equipped with an easy-to-reach, red, emergency switch, which when pressed will immediately cut power to the motor/actuator and prevent the machine from moving.

A future upgrade to the UTM would be interlock switches on guarding doors so that the machine is unusable if any of these door are open. 

### Burns 

The machine electronics have been designed to effectively radiate away any heat generated during normal operation. However, during long periods of testing under high loads is is possible that certain components, such as the motor driver may become extremely hot. This may result in burns to fingers/hands if these components are touched. It is suggested that the electronics are housed in a suitable enclosure, with a case fan to assist with cooling these components during use. The case will also ensure that people are not tempted to touch any electrical components during operation.  


