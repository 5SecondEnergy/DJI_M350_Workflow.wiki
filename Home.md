**PRE-FLIGHT PREPARATION**

1.Setting up a flight route

2.Firmware updates

**SURVEY AREA PREPARATION**
Required Materials:
   Emlid rs device
   Emlid Flow app
   stable tripod/stadia rod 

1. Setting up local rtk via EmlidReach
1.1 Setting up the emlid

1.2 Connecting to the Emlid

    After turning on the emlid device it will begin connecting to overhead satellites. After a short while the emlid will create its own wifi hotspot and bluetooth signal. Next, connect your device with the emlid flow app to the emlid's hotspot connection and open the emlid flow app. There you will connect the app to the emlid device via wifi connection. 
    If after a while there is no hotspot connection the device may be set to connect to another wifi network. In which case connect your emlid flow app to the emlid device via bluetooth connection and check to make sure the wifi is set to hotspot mode.

1.3 Establishing a base point
    
     In the emlid flow app set the correction input to OFF and the correction output to LOCAL NTRIP. Next under base settings configure the settings to set the coordinate entry method to average single. Next, check the antenna height to make sure it matches the height of your tripod/stadia rod (standard stadia rod length is 2 meters). Finally set an averaging time for the emlid to estimate its location. The longer the averaging time the more accurate the base coordinates will be. For the most precise coordinates it is recommended to use the emlid studio program to perform ppk corrections with data from a nearby base station, however for less precise missions an estimation of 15-20 minutes typically suffices. After the point has finished averaging reconfigure the base settings to make it manual input. The emlid should automatically input the averaged base point into the manual coordinates, however if using post processed coordinates they will have to be entered manually. Ensure to take note of the base coordinates if you are planning on doing multiple flights over an extended period of time at the same location, as you should use the same base location and coordinates for consistency between missions.

1.4 Setting the M350 to receive corrections from the emlid

     Set up the M350 drone and turn it on along with the controller. In the controller, connect the controller to the emlid's hotspot wifi. Next, enter the camera view of the drone and in the top right of the screen tap the three dots to access the settings. Inside the settings go into the RTK settings (displayed by a picture of a satellite) and 


2. Setting
3. Establishing Landing Zone
**FLYING THE M350**
1. Preflight checklist
2. Conducting the flight

**PROCESSING IN DJI TERRA**


