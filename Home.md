# Electronics verification and setup

With the electronics assembled as previously described, setup is required and some basic checks need to be performed before components are elements are connected together and the unprotected “brick” power supply utilised.

For this process, a multimeter and suitably rated current-limited bench power supply will be required. Note that extremely low cost multimeters (e.g. sub £10) may be lacking in voltage precision for aspects of this setup process. Use of "switching" (switchmode) bench supplies (i.e. typified by their low cost, light weight and high current ratings) is also discouraged as their current limiting is slow to respond. Quality "linear" or "hybrid" supplies are strongly recommended. Before commencing:

* Ensure that the main controller board, amplifier board and raspberry pi are all disconnected from one another
* Ensure that no jumper links are installed on either the controller or amplifier board
* As shown in the photo below: 
  * A bridging connector for the external interlocks / estops needs to be prepared and installed on the external estop connector
  * The estop needs to be coupled up to the flying leads on the controller board and reset
  * Two bare wires need to be soldered to the DC jack socket pads to permit connection of the bench power supply
  * A pair of LED panels need to be temporarily prepared for connection to the controller with wires (if not already outfitted) terminated in the pluggable terminal blocks purchased. They are shown connected to the controller in the photo for reference (orange = +v, black = 0v), and should be otherwise disconnected at this point.
  * The bench surface on which the setup will be performed needs to be free of metallic filings/material/component leg trimmings/solder
  * In the following setup, note that trim pots do not have mechanical resistance at the end of their travel, hence the steps to identify when they are correctly set

![Electronics setup connections](https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/Electronics%20setup%20connections.jpg)

In the process described, basic current limited tests of the crowbar circuits will be performed to verify their functionality. Tests that replicate their ability to handle a converter module fault condition (i.e. the successful tripping of the resettable fuses with the full 24V, 6.25A of the brick power supply appearing at the output of the converters, and the ability to successfully maintain this condition) is beyond the scope of this guide, but a suggested additional step before sensitive components are connected.

Setup process:
1. Check basic part orientation, particularly electrolytic capacitors and diodes. Check fitted resistor values. Visually inspect the boards to ensure solder bridges have not occurred between pads. Test the continuity of cut tracks to ensure they have been successfully separated.
2. Test the LED strips/panels you have purchased with the bench power supply at their rated voltage, and note the current drawn. For the large COB panels specified and purchased at the time of writing, this was 1.2A at 12V, and for the linear strips, 0.9A. Do not run them at this level for more than 10 seconds without additional heatsinking provisions. 

![LED Panel current test](https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Panel%20current%20test.jpg)

Particular pins on converter board ICs will be probed onto in the following steps, these are shown in the photo below. Where only one meter probe is visible in the photos, the negative meter probe is attached to the bare wire just soldered to the negative of the DC input jack. The same pin of the large IC is probed to on both the constant voltage ("CV", +5V and motor supply boards, U10 and U6) and constant voltage/constant current ("CV/CC", LED supply, U1 and U4) DC-DC converter boards. Note in this setup process, the final nylon nuts had yet to be added to fully mount the converter and load cell amplifier boards in place.

![LED Converter pins labelled](https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Converter%20pins%20labelled.jpg)

3. Adjust trimmer potentiometers to give appropriate initial setup conditions:

    1. Adjust voltage setpoints of all converters such that a 0-50 ohms is present between their +V output and pin 2 (labelled "A" previously) of the switching regulator ICs to achieve a minimum voltage output setting. With the specified modules, this is achieved by rotating the pot nearest the module power input in the case of the CV/CC modules (top photo), or the only pot in the case of the CV modules (bottom photo), counter clockwise. Perform this for all four modules.

![LED Converter set low voltage](https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Converter%20set%20low%20voltage.jpg)

![5V Converter set low voltage](https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/5V%20Converter%20set%20low%20voltage.jpg)    

    
    2. Adjust current setpoints of both CV/CC converters such that 0-50 ohms is present between ground and pin 2 of the op amp IC (labelled “B” previously) to achieve a minimum current output setting. With the specified modules this is by rotating the pot nearest module output, counter clockwise. Then rotate the pot 1 turn clockwise to produce a low non-zero current setting.

![LED Converter set low current](https://github.com/materiom/UTM/blob/main/docs/doc%20images/electronics%20setup/LED%20Converter%20set%20low%20current.jpg)


    3. test
