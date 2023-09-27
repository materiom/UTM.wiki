# Digital Linear Scales

Please see [ Control-System => Digital Linear Scales ] for information on how to integrate the scales into the control system


# Load Cells

Please see [ Control-System => Load Cell ] for information on how to integrate the load cell amplifiers into the control system


# Electronics verification and setup

With the electronics assembled as previously described, setup is required and some basic checks need to be performed before components are elements are connected together and the unprotected “brick” power supply utilised.

For this process, a multimeter and suitably rated current-limited bench power supply will be required. Note that extremely low cost multimeters (e.g. sub £10) may be lacking in voltage precision for aspects of this setup process. Use of "switching" (switchmode) bench supplies (i.e. typified by their low cost, light weight and high current ratings) is also discouraged as their current limiting is slow to respond. Quality "linear" or "hybrid" supplies are strongly recommended. The photos also show a dedicated "trimmer adjustment" tool being used - a small tip flat screwdriver is equally suitable. Before commencing:

* Ensure that the main controller board, amplifier board and raspberry pi are all disconnected from one another. The jog control should also be disconnected.
* Ensure that no jumper links are installed on either the controller or amplifier board
* As shown in the photo below: 
  * A bridging connector for the external interlocks / estops needs to be prepared and installed on the external estop connector
  * The estop needs to be coupled up to the flying leads on the controller board and reset
  * Two bare wires need to be soldered to the DC jack socket pads to permit connection of the bench power supply
  * A pair of LED panels need to be temporarily prepared for connection to the controller with wires (if not already outfitted) terminated in the pluggable terminal blocks purchased. They are shown connected to the controller in the photo for reference (orange = +v, black = 0v), and should be otherwise disconnected at this point.
  * The bench surface on which the setup will be performed needs to be free of metallic filings/material/component leg trimmings/solder
  * In the following setup, note that trim pots do not have mechanical resistance at the end of their travel, hence the steps to identify when they are correctly set

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Electronics%20setup%20connections.jpg" alt="Electronics setup connections" height="700px"/>
</p>

In the process described, basic current limited tests of the crowbar circuits will be performed to verify their functionality. Tests that replicate their ability to handle a converter module fault condition (i.e. the successful tripping of the resettable fuses with the full 24V, 6.25A of the brick power supply appearing at the output of the converters, and the ability to successfully maintain this condition) is beyond the scope of this guide, but a suggested additional step before sensitive components are connected.

Setup process:
1. Check basic part orientation, particularly electrolytic capacitors and diodes. Check fitted resistor values. Visually inspect the boards to ensure solder bridges have not occurred between pads. Test the continuity of cut tracks to ensure they have been successfully separated.
2. Test the LED strips/panels you have purchased with the bench power supply at their rated voltage, and note the current drawn. For the large COB panels specified and purchased at the time of writing, this was 1.2A at 12V, and for the linear strips, 0.9A. Do not run them at this level for more than 10 seconds without additional heatsinking provisions. 

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Panel%20current%20test.jpg" alt="LED Panel current test" height="700px"/>
</p>

Particular pins on converter board ICs will be probed onto in the following steps, these are shown in the photo below. Where only one meter probe is visible in the photos, the negative meter probe is attached to the bare wire just soldered to the negative of the DC input jack. The same pin of the large IC is probed to on both the constant voltage ("CV", +5V and motor supply boards, U10 and U6) and constant voltage/constant current ("CV/CC", LED supply, U1 and U4) DC-DC converter boards. Note in this setup process, the final nylon nuts had yet to be added to fully mount the converter and load cell amplifier boards in place.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Converter%20pins%20labelled.jpg" alt="LED Converter pins labelled" height="700px"/>
</p>

3. Adjust trimmer potentiometers to give appropriate initial setup conditions:

* Adjust voltage setpoints of all converters such that a 0-50 ohms is present between their +V output and pin 2 (labelled "A" previously) of the switching regulator ICs to achieve a minimum voltage output setting. With the specified modules, this is achieved by rotating the pot nearest the module power input in the case of the CV/CC modules (top photo), or the only pot in the case of the CV modules (bottom photo), counter clockwise. Perform this for all four modules.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Converter%20set%20low%20voltage.jpg" alt="LED Converter set low voltage" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/5V%20Converter%20set%20low%20voltage.jpg" alt="5V Converter set low voltage" height="700px"/>
</p>
    
* Adjust current setpoints of both CV/CC converters such that 0-50 ohms is present between ground and pin 2 of the op amp IC (labelled “B” previously) to achieve a minimum current output setting. With the specified modules this is by rotating the pot nearest module output, counter clockwise. Then rotate the pot 1 - 1.5 turn clockwise to produce a modest non-zero current setting.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Converter%20set%20low%20current.jpg" alt="LED Converter set low current" height="700px"/>
</p>

* Adjust the three crowbar adjustments until about 2.2Kohm is present between their associated test pad and ground to increase their trip point to as high a value as possible. Assuming the pots are fitted with the correct orientation, rotate clockwise until the resistance stops falling: TP1 for RV1 (top photo), TP2 for RV2, TP3 for RV3 (bottom photo).

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Crowbar%20set%20high%20trip%20point.jpg" alt="LED Crowbar set high trip point" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Motor%20crowbar%20set%20high%20trip%20point.jpg" alt="Motor crowbar set high trip point" height="700px"/>
</p>

4. With all the jumpers previously removed and external hardware disconnected, the power only reaches the green power LED, DC-DC converter modules and crowbar circuits at this stage. Using a current limited supply, apply 1V with 0.01A limit set to the wires attached to the DC jack socket. Current drawn should be less than 5mA at this stage. Check that 1V is reaching the converter module inputs with the correct polarity.

5. Turn off the supply and increase the current limit to 0.1A. Turn on the supply and increase to 4V. Less than 50mA total current should be drawn. Check that some output voltage is now present on the outputs of all four converter modules.

6. Continue slowly increasing the supply voltage to 24V. LEDs will illuminate on the CV/CC modules (though which LEDs are lit is indeterminate at this stage). The green power LED installed on the underside of the PCB should also be lit. All four converter modules should now be producing around 1-2V of output. Less than 50mA total current should still be drawn.

7. Adjust the CV module that provides power to the Pi, etc (U10), firstly to 5.0V +/- 0.1V (photo below). At this point, TP4 should be about 1.16V (i.e. less than 1.24V trip level). Continue increasing the CV set point. Before 5.5V is reached, the crowbar should trip, putting the power supply into current limit and outputting only a few volts. This verifies basic functioning of the crowbar.  

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/5V%20Converter%20set%20voltage.jpg" alt="5V Converter set voltage" height="700px"/>
</p>

8. Turn off the supply to reset the crowbar. Rotate the voltage setting pot a few turns counterclockwise to reduce the output. Turn the supply back on again (24V). Adjust the voltage setting pot to produce the desired 5.0V +/- 0.1V again.

9. Install the jumpers in the “setup” positions for the LEDs (JP14) as shown in the photo below. This provides the +5V just configured direct to the CV/CC modules, emulating a 100% brightness setting from the pro micro microcontroller. The green LEDs should now be lit on both CV/CC modules (constant voltage control) – if instead a blue LED remains lit, a slight further increase of the current setpoint should change to the green LED being lit.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Jumper%20setup%20position.jpg" alt="LED Jumper setup position" height="700px"/>
</p>

10. Given the LED test results, for the CV/CC module shown in the below photos (U1), adjust the output to 12.0V as per the top photo (the rated voltage of the LEDs). Adjust the crowbar test point to be at ~1.21V at this point (bottom photo, TP1 RV1, remembering TP voltage increases as the pot is rotated counter clockwise, i.e. decreasing the voltage at which a crowbar trip would occur). Verify the functioning of the crowbar in a similar manner to before. Slowly increase the voltage set point of the CV/CC module: when the crowbar trips, the module should change to constant current mode (green LED goes out, red and blue LEDs become lit).

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Converter%20set%20voltage.jpg" alt="LED Converter set voltage" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Crowbar%20set%20trip%20point.jpg" alt="LED Crowbar set trip point" height="700px"/>
</p>

11. Turn off the supply to reset the crowbar. Rotate the voltage setting pot a few turns counterclockwise to reduce the output. Turn the supply back on again (24V). Adjust the voltage setting pot to produce the desired 12V again.

12. Change the multimeter onto the 10A (or similar range) - usually by changing probe plugs to different sockets. By metering directly across the module output terminals (not the CV/CC +V output and the power supply ground), adjust the output current to 0.7A as shown in the photo below (the 0.1A power supply current limit previously set should be sufficient for this step). This represents a conservative maximum for the lowest rated LED strip - an instrument version 2 suggestion overcomes this permitting use of mismatched LEDs. When probes are removed from a module (or with a bad connection), the voltage overshoot can cause the crowbar to trip and the associated module will stay in constant current mode (red and blue LEDs lit rather than returning to green) in which case turning the supply off and on would be needed to reset the crowbar. Be certain to change the meter leads back to the volts/ohms sockets after performing this current measurement/setup.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Converter%20set%20current.jpg" alt="LED Converter set current" height="700px"/>
</p>

13. Repeat steps 10-12 for the other CV/CC module (U4, TP2, RV2).

14. Turn the supply voltage down to zero and turn off the supply. Install a LED panel on one of the LED outputs. Turn up the power supply current limit to 1A. Turn on the supply and slowly increase the applied voltage. The LED panel should start to light around 10V. Just after this, the green LED will transition to the blue LED on the associated converter. Current should peak at about 0.7A around 12V , then the red LED will light along with the blue LED (constant current mode). The supply current will fall as supply is increased further to 24V. Return the supply back to 0V, then swap the LED panel to the other output and perform the same test.

15. LED setup is now complete. Turn off the supply. Move both LED jumpers from the setup position into the normal operating position as per the photo below. Note going forward at this point that commanding the LEDs to be off (e.g. zero level control signal from the pro-micro with no running code currently) may result in the panels being off, on dim, or flickering - this is expected and would need additional development work to overcome.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/LED%20Jumper%20normal%20position.jpg" alt="LED Jumper normal position" height="700px"/>
</p>

16. With power turned off, install the two pi power jumpers (JP12, top photo). A low resistance path should now be present between the +V output of the associated CV converter (U10) and the VCC pin of the pro-micro (bottom photo).

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/5V%20Jumpers%20installed.jpg" alt="5V Jumpers installed" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/5V%20Check%20continuity%20to%20pro%20micro.jpg" alt="5V Check continuity to pro micro" height="700px"/>
</p>

17. Remove the LED panel and turn the power supply current limit down to 0.15A. Starting from 0V, turn on the supply and slowly increase the voltage. The pro-micro should light up at about 3.5V. Continue to increase the supply to 24V if current is not exceeding the power supply limit set.

18. Verify that 5V is present on:
* Pins 2 and 4 of the GPIO header (top photo below, showing pin 2)
* The HV pin of the level shifter board (bottom photo below) – probing to the pin that is labelled as “HV” as opposed to the location in the photo

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/5V%20Check%20GPIO%20header%20voltage.jpg" alt="5V Check GPIO header voltage" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/5V%20Check%20level%20shifter%20voltage.jpg" alt="5V Check level shifter voltage" height="700px"/>
</p>

19. A further check of the GPIO pins is now optional, but strongly recommended. Since a 3.3V supply is not yet present from the Pi, it is possible that pins 1, 3, 5, 13, 16, 17, and 18 of the GPIO header (along with the fan 3V3 header pin) may show some voltage. A 5V level equal to that on pins 2 and 4 should however not be present elsewhere on the GPIO header. For a continuity test of 5V/3V3/ground with power removed to all pins, the pressed estop will present an additional ground on pin 13.

20. With power applied, download the motor/light test program to the pro-micro by plugging in a micro USB lead to the pro micro. Programming the pro micro should not be performed without the main board feeding power to the pro micro directly, as this will attempt to power all the electronics from the USB connection.

21. Unplug the programming lead from the pro micro, then turn the supply off and increase the current limit to 1.5A. Attach the two led panels (LEDs should never be connected whilst power is applied to the main board, which would result in a current spike). Reapply 24V. The panels should now alternately fade.

22. Turn off the supply, reduce the current limit to 0.15A, disconnect the LED panels and reapply 24V. 

23. Check that the motor driver converter output (U6) is around 1.5-2V. Connect the motor power jumpers (JP1, top photo). Whilst monitoring the converter output voltage, slowly increase it to 5V (bottom photo). Minimal change in current draw should result. 

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Motor%20jumpers%20installed.jpg" alt="Motor jumpers installed" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Motor%20converter%20set%20voltage.jpg" alt="Motor converter set voltage" height="700px"/>
</p>

24. Between the cathode of D5 and anode of D2 (i.e. the legs in the air, if fitted correctly) a slowly oscillating positive-negative voltage should be present (photo below).

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Motor%20bridge%20output%20test.jpg" alt="Motor bridge output test" height="700px"/>
</p>

25. Increase the converter output voltage to 24V (given the actuator specification and no additional speed reduction currently desired). Adjust the crowbar setpoint for the motor (TP3, RV3) to 1.19V. Verify that this crowbar works by instead adjusting the voltage at TP3 higher (counter clockwise pot adjustment) until it trips and the power supply goes into current limit. 

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Motor%20crowbar%20set%20trip%20point.jpg" alt="Motor crowbar set trip point" height="700px"/>
</p>

26. Turn off the supply to reset the crowbar. Rotate the crowbar setting pot a few turns clockwise to increase the trip point (reduce the voltage at TP3). Reapply 24V and adjust TP3 to be 1.18V.

27. Turn off the supply. Increase the current limit to ~2A. Ensure the estop is reset. Plug in the actuator and LED panels. Turn on the supply. The actuator should be oscillating in small movements back and forth along with the previous alternately fading LED panels.

28. Turn off the supply and decrease the voltage to zero. Decrease the current limit to 0.2A. Disconnect the actuator and LED panels. Connect the load cell amplifier board via a ribbon cable.

29. Turn on the supply, starting at 0V.  At 2V, the pin of JP1 furthest from the linear regulator on the amplifier board (top photo) should have about 1.2V on it, this being provided by the linear regulator. The pin closest to the regulator should be very close to 0V. At 3.5V when the DC-DC converters start to operate, the two pins should be about 2.5V, with the pin closest to the regulator being brought up via the clamp diodes between the digital and analogue supply rails. The same voltage as measured on the latter should now be present on the analogue power pins on the load cell amplifier  modules, with a slightly higher voltage appearing on the digital power pins (bottom photo). Slowly continue to increase the supply voltage monitoring these pins. The analogue/digital supply rails and voltages on either side of the JP1 jumper should reach 5V and stop increasing as the supply voltage is gradually increased all the way up to 24V.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Amplifier%20voltage%20check%201.jpg" alt="Amplifier voltage check 1" height="700px"/>
</p>

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Amplifier%20voltage%20check%202.jpg" alt="Amplifier voltage check 2" height="700px"/>
</p>

30. Turn off the supply and reduce the voltage to 0V. Install JP1 on the amplifier board (photo below). Connect both load cells. Attach the raspberry pi to the GPIO connector and the cooling fan to the appropriate fan header pins. Remove any inserted SD cards (to avoid corruption with a slow power application). Connect a keyboard/mouse/screen. Turn up the current limit on the power supply to 2A. Slowly apply power. The raspberry pi should successfully power up, with maximum supply current requirement at any point in the process of increasing the supply voltage on the order of 0.8A.

<p align="center">
<img src="https://github.com/materiom/UTM/blob/main/Docs/Doc%20images/Electronics%20-%20setup%20and%20test/Amplifier%20jumper%20installed.jpg" alt="Amplifier jumper installed" height="700px"/>
</p>

31. Adjust the converter module supplying the Pi as to make the digital supply line to the load cell amplifiers (being supplied from this converter) between 0 to 0.1V above the analogue supply line (e.g. VDD is 0-0.1V above VCC on the HX711 module or the associated pads, as per the photo below). This means with an increase in Pi processing load, or a removal of one of the load cells, the diodes between these rails should avoid conduction.


#### Documentation notes: ####
0.1V setup photo
Voltage setpoint was too close on motor DC-DC converter crowbar
