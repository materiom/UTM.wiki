# Overview 

The control system is split into two distinct parts, the backend control system (Python) and the frontend graphical user interface (Electron/Nodejs). Both the back and front ends of further split into different modules. This 'separation of concerns' is to enable different sections of the software to be upgraded in the furture without affecting the overaall functionality or requiring the whole code base to be refactored.


# Control system (v1) - Python

The v1 control system has been designed in Python (v3.9) to make it easy for UTM users to follow and modify the code.


### Control infrastructure

<img src="https://github.com/materiom/UTM/blob/d36110b1c364bd285d672055d6cf402f06e0dcad/gui/UTM_system_schematic.png" width="600" />

### Headless backend 

The control system is designed to run completely headless (without any user interface) if required. This headless behaviour has been designed in from v1 so that new GUIs could be designed by users. It also enables the future development of robotic UTM 'cells', where testing for multiple UTMs could be coordinated from a centralised management workstation.  

### Commands - ZeroMQ

Commands are sent between the GUI and control system `Controller` class using [ZeroMQ](https://zeromq.org). Two interprocess communications Unix sockets (`pub.ipc`, `sub.ipc`) are used in a publisher-subscriber model. ZeroMQ was chosen early in the UTM development as its performance is far superior to using `stdin` `stdout` when using Node.js `child_process` to `spawn` Python scripts. It also allows the possibility of `controller.py` to be automatically run when the Raspberry Pi boots up.

The Publisher socket (`pub.ipc`) publishes commands from the GUI to the Controller. It is bound by Node.js in the Electron GUI application and subscribed to by the `Controller` Python class.

The Subscriber socket (`sub.ipc`) publishes data from the Controller back to the GUI. It is bound by Python in the `Controller` class and subscribed to by the Node.js in the Electron GUI.

In order to write bespoke GUI applications the ZeroMQ sockets must be used to communicate

#### Commands Reference

  - Controller
    - `cmd:enable` - Enables the controller
    - `cmd:disable` - Disables the controller and halts the motor


## Command protocol



## Motor control

The UTM linear actuator is controlled by the `Motor` class from motor.py. It acts as the intermediary between the the main controller class and the main micro-controller (UTM v1 => Arduino Pro Micro). The `Motor` class contains methods to enable, disable, start, stop, change direction of the motor. It also has a method to change the brightness of the LED panels on the main UTM printed circuit board if a camera is required to image the test sample.

Commands are all routed through the `Controller` class, which then calls `Motor` methods based how the command is parsed.

The `Motor` class is imported into the `controller.py` script and initialised based on the `{ motor : {...}}` section of the configuration file. 

## Load Cell

The load cell on the UTM is connected to the main frame and upper sample grips. This enables the UTM to measure the force on a sample as it is tested. In the v1 design two physical load cells are connected the amplifier main PCB; a 50kg load cell and a 1000 kN load cell. The `load_cell.py` script contains a `LoadCell` class, which abstracts the interaction between the `Controller` class and the two 24 bit amplifiers (HX711 and NAU7802 breakout boards). The `LoadCell` class enables both amplifiers to be configured and read using the same method calls rather than having to create separate load cell classes for each amplifier. Through the `LoadCell` class you can `tare`, `calibrate` and `read` load cell force values. In some cases a user might find that the want to work with raw bit values from the load cell amplifiers and convert to forces/weights using their own code. This is not accounted for in the current code base but it is simple to add in a `read_raw` function.   

## Digital Linear Scales

The digital linear scales installed on the UTM are used to measure the displacement of the lower sample grips during a test. As the linear actuator acts on a lever arm away from the sample, the rate of displacement of the actuator and the sample grips are not constant with each respect to each other. Therefore the linear scales enables a more accurate measure of displacement and displacement rate (speed) during a test.

The digital linear scales used in the v1 UTM were bought from ebay.


## Optical/Video Strain measurement





# Graphical User Interface



## Installation

On Raspberry Pi 4B (4/8GB models)

### Python 3



## Overview






### Nodejs / Electron 


