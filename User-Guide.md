# UTM configuration

The UTM installation files comes with a basic configuration file to get started with the UTM. This is found in `/config/default.db`. If the configuration is altered in the GUI, a new `user.db` configuration will be created. The UTM will prefer the `user.db` configuration at all times over the `default.db`


## Modules


### Controller


### Load Cell


### Digital Extensometer


### Video Extensometer (optional)


### Data Logger





## Machine manual control


  - Enable/disable the machine
  - Move the actuator/grips
  - Move the actuator to a known position
  - Turn the LED Panels on/off and change brightness






## Setting up a test
There are 3 key requirements that need to be fulfilled before a test can be conducted
  1. Define a test `Method`
  2. Create a `Sample` to be tested
  3. Define the `Material` that the sample is made from 
  

### Define a test Method

#### Creating a new method
  - The UTM GUI allows a user to define a brand new `Method` from scratch.
  - Once a new `Method` has been defined in the front panel it can be saved to the database for reuse in other tests

#### Importing an existing `Method` into the database from a file
  - Import a UTM Method file into the database so that it can be used for a test on a different machine


#### Exported a UTM `Method` file
 

#### Load the test into the current UTM test program


### Materials



### Samples
  - Define a `Sample` type
  - Measure the `Sample` geometry and enter the required measurements in the correct input boxes
  - Once the required `Sample` information is correct the box will glow green and you can continue 


### Loading a Sample
The instructions in this section assume that the UTM has already been setup correctly for the type of test. If not, then you should follow the relevant sections of this manual in order to swap toolsets, realign the entire tool chain and re-zero the load cell. 
  
  - Tensile test
  - Compression test

### Pre-test safety checks
  - Ensure nothing will foul on any moving parts of the UTM during a test.
  - If you suspect your sample is brittle use some form of guard screen to prevent any broken pieces of sample from potentially causing yourself or any bystanders injury. Safety glasses are recommended as an absolute minimum for anyone operating or in the local vicinity of a UTM during an active test.

## Conducting the test

### Start test

Once the test `Method`, `Sample` and `Material` are all properly defined and loaded into the front panel all signals will glow green and the `Test Start` button will be enabled. Pressing the `Start Test` button will enable the machine motor and start the test procedure according to the test `Method`.

During the test, live data for force vs displacement and stress vs strain will be plotted in the plot window of the front panel. 

### End test

#### Automatic ending a test using a method


#### Manually ending a test



## Test Results


## View test results


## Explore test results


## Export test results to CSV format




# Logs and Alarms
