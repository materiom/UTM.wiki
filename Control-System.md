# Overview 

The control system is split into two distinct parts, the backend control system (Python) and the frontend graphical user interface (Electron/Nodejs). Both the back and front ends of further split into different modules. This 'separation of concerns' is to enable different sections of the software to be upgraded in the furture without affecting the overaall functionality or requiring the whole code base to be refactored.


# Control system (v1) - Python

The v1 control system has been designed in Python (v3.9) to make it easy for UTM users to follow and modify the code.

### Headless backend 
The control system is designed to run completely headless (without any user interface) if required. This headless behaviour has been designed in from v1 so that new GUIs could be designed by users. It also enables the future development of robotic UTM 'cells', where testing for multiple UTMs could be coordinated from a centralised management workstation.  

### Control infrastructure

<img src="https://github.com/materiom/UTM/blob/d36110b1c364bd285d672055d6cf402f06e0dcad/gui/UTM_system_schematic.png" width="600" />



## Motor control



## Load Cell




## Digital Extensometer



## Optical/Video Strain measurement





# Graphical User Interface



## Installation

On Raspberry Pi 4B (4/8GB models)

### Python 3



## Overview






### Nodejs / Electron 


