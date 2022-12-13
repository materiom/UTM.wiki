## GUI Installation

For Raspberry Pi 4B (4/8GB models) - Running Debian Bullseye

It is also possible to use other operating systems such as Debian Buster or Ubuntu MATE but it is left to the user to install the software on these. Node.js/Electron and Python 3.X are all supported out of the box on other Raspberry Pi operating systems.

It is suggested that the UTM software is installed on a fresh operating system to prevent conflicts with any existing software.

Before you start the installation, make sure the Raspberry Pi is completely up-to-date by running the following commands in Terminal

```
sudo apt update
sudo apt upgrade
```

### Node.js and Electron.js (App framework)

  - Node.js - Recommended v18.12.0 but other versions > v18 may work
    - ```
      $ curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
      $ sudo apt-get install nodejs
      ```
    - Test that Node.js was installed correctly with `$ node -v`
 
  - Node modules
    - Install all the node_modules from the package.json file by running `$ npm install` in the UTM directory. This command should install all the relevant modules with the correct versions.
    - NOTE: Electron MUST be v20.3.0. DO NOT USE v21 as there is a bug in the version of Chromium to do with ArrayBuffers that causes ZeroMQ to complain and the GUI will fail to work.
    - ZeroMQ can also complain if it is incorrectly installed for the ARM chips on the Raspberry Pi.
    - These last two help points need expanding as we attempt to install the software on more and more Raspberry Pis 




# User Guide

## General UTM configuration

The UTM installation files comes with a basic configuration file to get started with the UTM. This is found in `/config/default.db`. If the configuration is altered in the GUI, a new `user.db` configuration will be created. The UTM will prefer the `user.db` configuration at all times over the `default.db`


### Module configuration


#### Controller


#### Load Cell


#### Digital Extensometer


#### Video Extensometer


#### Data Logger





## Machine manual control


  - Enable/disable the machine
  - Move the actuator/grips
  - Move the actuator to a known position
  - Turn the LED Panels on/off and change brightness






## Conducting a test

### Test methods




### Samples



### Start test



### End test


#### Automatic ending a test using a method



#### Manually ending a test


## Test Results


## View previous tests


## Explore test results


## Export test results to CSV format




# Logs and Alarms

