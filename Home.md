# Electronics verification and setup

With the electronics assembled as previously described, setup is required and some basic checks need to be performed before components are elements are connected together and the unprotected “brick” power supply utilised.

For this process, a multimeter and suitably rated current-limited bench power supply will be required. Note that extremely low cost multimeters (e.g. sub £10) may be lacking in voltage precision for aspects of this setup process. Use of "switching" (switchmode) bench supplies (i.e. typified by their low cost, light weight and high current ratings) is also discouraged as their current limiting is slow to respond. Quality "linear" or "hybrid" supplies are strongly recommended. The photos also show a dedicated "trimmer adjustment" tool being used - a small tip flat screwdriver is equally suitable. Before commencing:

* Ensure that the main controller board, amplifier board and raspberry pi are all disconnected from one another
* Ensure that no jumper links are installed on either the controller or amplifier board
* As shown in the photo below: 
  * A bridging connector for the external interlocks / estops needs to be prepared and installed on the external estop connector
  * The estop needs to be coupled up to the flying leads on the controller board and reset
  * Two bare wires need to be soldered to the DC jack socket pads to permit connection of the bench power supply
  * A pair of LED panels need to be temporarily prepared for connection to the controller with wires (if not already outfitted) terminated in the pluggable terminal blocks purchased. They are shown connected to the controller in the photo for reference (orange = +v, black = 0v), and should be otherwise disconnected at this point.
  * The bench surface on which the setup will be performed needs to be free of metallic filings/material/component leg trimmings/solder
  * In the following setup, note that trim pots do not have mechanical resistance at the end of their travel, hence the steps to identify when they are correctly set

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/Electronics%20setup%20connections.jpg" alt="Electronics setup connections" height="700px"/>
</p>

In the process described, basic current limited tests of the crowbar circuits will be performed to verify their functionality. Tests that replicate their ability to handle a converter module fault condition (i.e. the successful tripping of the resettable fuses with the full 24V, 6.25A of the brick power supply appearing at the output of the converters, and the ability to successfully maintain this condition) is beyond the scope of this guide, but a suggested additional step before sensitive components are connected.

Setup process:
1. Check basic part orientation, particularly electrolytic capacitors and diodes. Check fitted resistor values. Visually inspect the boards to ensure solder bridges have not occurred between pads. Test the continuity of cut tracks to ensure they have been successfully separated.
2. Test the LED strips/panels you have purchased with the bench power supply at their rated voltage, and note the current drawn. For the large COB panels specified and purchased at the time of writing, this was 1.2A at 12V, and for the linear strips, 0.9A. Do not run them at this level for more than 10 seconds without additional heatsinking provisions. 

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Panel%20current%20test.jpg" alt="LED Panel current test" height="700px"/>
</p>

Particular pins on converter board ICs will be probed onto in the following steps, these are shown in the photo below. Where only one meter probe is visible in the photos, the negative meter probe is attached to the bare wire just soldered to the negative of the DC input jack. The same pin of the large IC is probed to on both the constant voltage ("CV", +5V and motor supply boards, U10 and U6) and constant voltage/constant current ("CV/CC", LED supply, U1 and U4) DC-DC converter boards. Note in this setup process, the final nylon nuts had yet to be added to fully mount the converter and load cell amplifier boards in place.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Converter%20pins%20labelled.jpg" alt="LED Converter pins labelled" height="700px"/>
</p>

3. Adjust trimmer potentiometers to give appropriate initial setup conditions:

* Adjust voltage setpoints of all converters such that a 0-50 ohms is present between their +V output and pin 2 (labelled "A" previously) of the switching regulator ICs to achieve a minimum voltage output setting. With the specified modules, this is achieved by rotating the pot nearest the module power input in the case of the CV/CC modules (top photo), or the only pot in the case of the CV modules (bottom photo), counter clockwise. Perform this for all four modules.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Converter%20set%20low%20voltage.jpg" alt="LED Converter set low voltage" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/5V%20Converter%20set%20low%20voltage.jpg" alt="5V Converter set low voltage" height="700px"/>
</p>
    
* Adjust current setpoints of both CV/CC converters such that 0-50 ohms is present between ground and pin 2 of the op amp IC (labelled “B” previously) to achieve a minimum current output setting. With the specified modules this is by rotating the pot nearest module output, counter clockwise. Then rotate the pot 1 - 1.5 turn clockwise to produce a modest non-zero current setting.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Converter%20set%20low%20current.jpg" alt="LED Converter set low current" height="700px"/>
</p>

* Adjust the three crowbar adjustments until about 2.2Kohm is present between their associated test pad and ground to increase their trip point to as high a value as possible. Assuming the pots are fitted with the correct orientation, rotate clockwise until the resistance stops falling: TP1 for RV1 (top photo), TP2 for RV2, TP3 for RV3 (bottom photo).

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Crowbar%20set%20high%20trip%20point.jpg" alt="LED Crowbar set high trip point" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/Motor%20crowbar%20set%20high%20trip%20point.jpg" alt="Motor crowbar set high trip point" height="700px"/>
</p>

4. With all the jumpers previously removed and external hardware disconnected, the power only reaches the green power LED, DC-DC converter modules and crowbar circuits at this stage. Using a current limited supply, apply 1V with 0.01A limit set to the wires attached to the DC jack socket. Current drawn should be less than 5mA at this stage. Check that 1V is reaching the converter module inputs with the correct polarity.

5. Turn off the supply and increase the current limit to 0.1A. Turn on the supply and increase to 4V. Less than 50mA total current should be drawn. Check that some output voltage is now present on the outputs of all four converter modules.

