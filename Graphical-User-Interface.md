
# Graphical User Interface



## GUI Installation

For Raspberry Pi 4B (4/8GB models) - Running Debian Bullseye

### Nodejs / Electron 

Before you start any installation, make sure the Raspberry Pi is up to date
```
sudo apt update
sudo apt upgrade
```

  - Node.js - v18.12.0
    - ```
      $ curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
      $ sudo apt-get install nodejs
      ```
    - Test that Node.js was installed correctly with `$ node -v`
 
  - Node modules
    - Install all the node_modules from the package.json file by running `$ npm install`. This command should install all the relevant modules with the correct versions.
    - NB Electron MUST be v20.3.0. DO NOT USE v21 as there is a bug in the version of Chromium to do with ArrayBuffers that causes ZeroMQ to complain and the GUI will fail to work.
    - ZeroMQ can also complain if it is incorrectly installed for the ARM chips on the Raspberry Pi.
    - These last two help points need expanding as we attempt to install the software on more and more Raspberry Pis 


# User Guide

## System configuration

The UTM installation files comes with a basic configuration file to get started with the UTM. This is found in `/config/default.db`. If the configuration is altered in the GUI, a new `user.db` configuration will be created. 


### Module configuration

### Machine manual control


#### Enable/disable the machine


#### Change actuator direction


#### Move the actuator to a known position


#### Turn the LED Panels on/off and change brightness




## Define a test method




## Define a sample




## Conduct a test


### Start test


### Pause test


### Resume test


### End test




## Test Results


## View previous tests


## Explore test results


## Export test results to CSV format




# Logs and Alarms