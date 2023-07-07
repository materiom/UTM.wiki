# Mechanical Testing on the UTM
There are 3 key requirements that need to be fulfilled before a test can be conducted
  1. Define and load a test `Method`
  2. Create a `Sample` to be tested
  3. Define the `Material` that the sample is made from 
  
  - SCREENSHOT OF THE FRONT PANEL WITH AREAS LABELLED 


## Define a test `Method`

### Creating a new `Method`
  - The UTM `Front Panel` allows a user to define a brand new `Method` from scratch
    - New `Method` SCREENSHOT
    
  - Once a new `Method` has been defined in the front panel it can be saved to the `Method Library` for reuse in other tests

### Importing an existing `Method` into the `Method Library` from a `Method` file

  - Open the `Method Library` modal window by clicking on the `Load From Library` button in the `Method` box - SCREENSHOT required
  - Click on the `Import` button in the `Method Library` window.   
  - Find the open the UTM `Method` file that you wish to import using the file dialog that opened.
  - The file will be then be read into the `Method Library` so that it can used in a `Test`
   
### Exporting a UTM `Method` file
  - Methods installed on the UTM can be exported to a JSON file so that it can be used with other UTM machines. By doing this you can share test recipes to replicate functionality and communicate exact test methods with other UTM users around the world. 
 
## Load the `Method` into the current UTM test program
  - Open the `Method Loader` modal window
  - Find the `Method` you want to use
  - Click on the `Load` button on the left hand side of the chosen `Method` in the table
  - Return to the `Front Panel` to check that the `Method` has been loaded.


## Samples
  - Define a `Sample` ID
    - This is a human-readable identification for the physical sample that you are testing. A unique ID is generated for each `Test` just before it is run but a sample ID helps users visually identify tests when viewing the results. You may have already designated each `Sample` with an ID when they were made.
    - It helps to write detailed information about the sample in this ID rather than using _Sample-01_, _Sample-02_ etc.. However, the `Method` and `Material` are both linked to the `Test` and `Sample` so it is not necessary to be overly complex i.e. _butyl_rubber_tensile_004_10mms_30mm_
    - The `Sample` ID is a searchable field in the `Results` page once the `Test` has been completed.
  - Define the `Material`
     - Please see the next section on [Materials](#materials) to learn how to use the materials database to define a material and add it to the `Sample`. Once a material has been entered into the materials database it is easy to link it to each `Sample` for future tests. 
  - `Sample` gauge `Cross Section` and measurements.
    - `Rectangular`
      - A simple, flat gauge length with a rectangular cross-section. Define the gauge length, width (side-to-side) and thickness (front-to-back) as shown in the front panel helper image.
      - You should measure each of the width and thickness at three different locations along its length and take the average of the measurements.
      - Once all the measurements are entered the cross sectional area will be automatically calculated
    - `Circular`
      - A constant circular cross section along the entire length of the sample. Define the gauge length and diameter.
      - You should measure each of the diameter at three different locations and rotations along its length and take the average of the measurements.
      - Once all the measurements are entered the cross sectional area will be automatically calculated
    - `Complex`
      - If your sample has a non-uniform cross-section then it is possible to manually enter the cross sectional area instead of individual measurements. 
  - Once the required `Sample` information is correct the surrounding border will change to green and you can continue to the next step 

## Materials
  The UTM has its own materials database, which can be accessed via the `Materials` tab at the top of the front panel 


## Loading a physical sample into the machine
The instructions in this section assume that the UTM has already been setup correctly for the type of test. If not, then you should follow the relevant sections of this manual in order to swap toolsets, realign the entire tool chain and re-zero the load cell. To load a sample into the machine, follow the videos below for the relevant test type. There may be some variations to the instructions if you have odd-shaped samples.
  
  - Tensile test
    - VIDEO LINK
  - Compression test
     - VIDEO LINK


## Pre-test safety checks
  - Ensure nothing will foul on any moving parts of the UTM during a test.
  - If you suspect your sample is brittle use some form of guard screen to prevent any broken pieces of sample from potentially causing yourself or any bystanders injury. Safety glasses are recommended as an absolute minimum for anyone operating or in the local vicinity of a UTM during an active test.

## Conducting the `Test`

### Starting the `Test`

Once the test `Method`, `Sample` and `Material` are all properly defined and loaded into the front panel all the boxes on the left hand side of the screen will be bordered with a green outline and a green tick will show in each box title. The `Start Test` button at the top of the front panel will be also be enabled. Pressing the `Start Test` button will enable the machine motor and start the test procedure according to the test `Method`. There is a short delay of 1-2 seconds before the motor will begin to move and the test will commence. This this stage the `Start Test` button will change to a red `Stop Test` button. If the `Stop Test` button is pressed the test will be immediately stopped and the machine disabled. The test method and sample information will remain loaded so that the test can be repeated if necessary. Please take note of whether the sample grips have moved and whether this initial displacement may affect your test results. It it possible to slowly move the grips back to the starting position by using the `JOG` functionality in the [manual controls](#machine-manual-control)  


### During the `Test`

During the test, live data for force vs displacement and stress vs strain will be plotted in the plot window of the front panel. These plots can be toggled using the tabs at the top of the plots.

It is also possible to change some basic plot settings.

### End test

#### Automatic ending a test using a method


#### Manually ending a test



## Test Results


## View test results


## Explore test results


## Export test results to CSV format

  - To export the data from each test, click on the `Export` icon at the right hand side of the selected test in the `Results` table.
  - By default each exported CSV file is given a default name of `{SampleID}_{TestID}.csv` so that it can be traced back to the original test data. When exporting you can choose a new filename if you wish as the test and sample data are included in the header lines at the top of the exported CSV file.
  - Each test must be exported manually as there is not currently a batch export option (as of software version V1.0.0)
  - You can import the test data into a spreadsheet program of your choice (Microsoft Excel, Apple Numbers, Libre Office Calc etc.) in order to view and analyse the raw test data. 

# UTM configuration

The UTM installation files comes with a basic configuration file loaded into the database. The configuration is edited via the `Settings` tab on the front panel. The configuration JSON data is also stored in the `configs` collection of the `utm` database of MongoDB and can be edited freely using the `mongo` command line tool. If any changes are not automatically picked up by the UTM software it should be closed and opened again to ensure that both the Node.js and Python subsystems are reading the correct configuration.

## Modules


### Controller
  - Script `./src/python/controller.py`
  - Config `config.controller`


### Load Cell
  - Script `./src/python/load_cell.py`
  - Config `config.load_cell`
  - Calibration process


### Digital Extensometer
  - Script `./src/python/digital_extensometer.py`
  - Config `config.digital_extensometer`


### Video Extensometer (optional and experimental)
  - Script `./src/python/camera.py`
  - Config - not defined

### Data Logger
  - Script `./src/python/data_logger.py`
  - Config `config.logger`




## Machine manual control


  - Enable/disable the machine
  - Move the actuator/grips - `JOG` function
  - Change `JOG` speed
  - <strike>Move the actuator to a known position</strike>
  - Turn the LED Panels on/off and change brightness



## Logs and Alarms

When the UTM is booted up, numerous Python scripts that control subsystems all generate log data. If any function creates and error then it will also be logged. Logs and alarm messages can be viewed directly in the front panel of the UTM by clicking on the `Logs` tab at the top of the window. 