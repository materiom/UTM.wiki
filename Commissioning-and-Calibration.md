# Overview

Detailed on this page are the actions required to commission the machine. This should only be done once both the mechanical and electrical systems have be built and installed.

The calibration steps are part of the commissioning process but can also be repeated periodically if you suspect the machine is not behaving as intended or is given erroneous results. It is also suggested that you calibrate the load cell and digital extensometer after you replace tensile grips/ compression platens, loosen/tighten the `Upper Loading Stack` or change the `Loading Pin` location.

Commissioning should only be required when the machine is first build or if it is moved to a new physical location where partial disassembly of the machine is required.

# Commissioning Checklist

  1. UTM configuration
     - Is the configuration file available? `/config/default.db` or  `/config/user.db`  

  2. Motor
     - []
     -  Does the motor move under manual 24 VDC power?
     - [] Does the motor move the actuator arm smoothly?
     - [] Can the motor move move to both ends of its range of motion?
     - [] 

  3. Digital extensometer scales
     1. Do the scales output data? - use `examples/digital_extensometer.py`
     2. Does the scale data readout match the displacement at the UTM grips being used?
     3. 

  
  4. Load Cell and amplifier(s)
     1. Does the load cell output data? - use `examples/load_cell.py` 
     2. Zero offset
     3. Linearity correction



# 1. Motor
## Commissioning

The recommended linear actuator used in the UTM v1 has internal limit switches, a magnetic tachometer and an electrical current readout. The motor will cut out if the actuator reaches the end of its travel at either end. When setting up the UTM for a mechanical test it is the job of the operator to ensure that the motor has enough travel remaining to complete the test.

## Calibration


### PID Tuning

This is a difficult subject to cover!



# 2. Digital Linear Scale

There are two types of linear scales or DRO scales (Digital Read Out) that are available and they either have an absolute or relative scale. Relative scales are more common and much cheaper that those with absolute scales but they will reset their zero point when they loose power i.e. when the UTM is turned off. Therefore before a batch of tests the scale will need to be re-zeroed or 'homed'. Scales with true absolute positioning will not require this but it is prudent to periodically check that the scale zero point has not drifted. Some scales are marketed as 'absolute' but are in fact 'relative. They attempt to maintain their zero calibration by never truly turning off when under battery power. The scales recommended in this guide for the UTM do have 'relative' positioning so this following procedure is required to zero the scales before tests. 

## Zeroing procedure for scales with relative positioning 


# 3. Motor - controlled




# 4. Load Cells

Load cells operate be converting strain in a flexible resistance unit (strain gauge) to a voltage. This voltage is typically very small so it is fed through an amplifier in order to provide a larger voltage signal to the rest of the electronics. UTM v1 has two distinct amplifier boards, which can be fed by one of two load cell `channels` (A or B). Only one channel and one load cell can be used at one time.

## Zero Offset


## Load linearity (bits to kN conversion)









# <strike>Video Strain Measurement / DIC</strike> TODO in UTM v2?