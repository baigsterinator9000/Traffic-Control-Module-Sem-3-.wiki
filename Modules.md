# List of modules
The solution was to implement the design using 5 modules:
1. Pulser Module
2. Counter Module
3. Decoder Module
4. Pedestrian Module
5. Traffic Control Module

The process will be performed accordingly by having a set of actions defined inside a state. There will be a state representing each set of actions and they will transition from one to the other as designated. The states will be implemented inside the traffic control module. Listed below are descriptions of all the modules.

## Pulser module
This module converts a set amount of clock cycles into a pulse. This produces the output for the counter module, it can be considered as another clock which takes place every 1 second. The duration is 1 second as this will be used as the delay time to represent a countdown in the final design. On a frequency of 1kHz it will have a master clock cycle every P= (1/1000) = 1ms. So, for a 1 second delay(1000ms) a 1000 clock cycles will be required. Every 1000 master clock cycles a pulse is sent as output. The module is also responsible for a blink counter, for which a pulse is sent out every 330 clock cycles. 
## Counter Module
This module is a simple counter which counts from zero to fifteen (4 bit). The count is incremented every clock cycle with the rising edge of the clock, and the clock input is from the output from the pulser module. Since the pulser module sends an output every 1000 main clock cycles (1 second), the count is incremented each second in real time at 1kHz frequency. Similarly, the module also contains a counter which represents a 3 bit count which is incremented every 330 main clock cycles (output from pulser), hence this count happens thrice in 1 second. The way the module works is shown in the flowchart below.
 
![](https://raw.githubusercontent.com/baigsterinator9000/Traffic-Control-Module-Sem-3-/master/Flowchartcounter.png)

##Decoder Module (LEDs):
The basic function of this module is to show a countdown timer on a 7-segment display decoder. The countdown will show numbers going down from 9 to 0 and the number will change every one second. Hence this module uses the output from the counter module and uses the count (that increments every 1 second) to turn on the LEDs in a set pattern as to show a number. The table below shows which number will be displayed for the count and the 8-bit pattern for them.
(*Reset will turn all the segments Off*)

![](https://raw.githubusercontent.com/baigsterinator9000/Traffic-Control-Module-Sem-3-/master/DecoderTable.PNG)

## Pedestrian Module
This module stores the memory for the pedestrians when the pedestrian input buttons are pressed on the hardware Traffic Module. Since, the buttons are pressed briefly the input has to be stored so that it can be used to do the particular action required after the state actions are taking place in during that state. The memory will be cleared once the particular action (Pedestrian light state) has taken place and will again be stored if the button is pressed again. The code behind this module is quite simple as it will only need to generate a latch which will store the value. The necessary signals are also used for clearing the memory. The module’s function can be represented through this flowchart.

![](https://raw.githubusercontent.com/baigsterinator9000/Traffic-Control-Module-Sem-3-/master/FlowchartPed.png)

## Traffic Control Module
This module is the main module of the entire system. It is comprised of a state machine which has a combination of mealy and moore states. It is responsible for performing all the actions required to satisfy the given problem requirements and send out the desired outputs to the main board. It does this by combining all, of the above-mentioned modules and linking the inputs and outputs accordingly and using states to perform actions. All the states used in this module and their brief descriptions are listed below:

### EWGreenIdle 
Keeps the light remain green for EW direction. In this state the EW lights display a green color and the NS lights display a red color, the counter and pulser is cleared and the countdown is disabled in this state. If a car or pedestrian from the NS direction is detected the next state is assigned as EWCountDown. If an EW pedestrian is detected the next state becomes EWPed.
### EWCountDown 
Starts a countdown from 9 to 0 to change EW lights from green to amber. The EW lights are green in this state and the NS are still red, the Display for the ‘Decoder module’ is turned on so that the countdown may be seen in the 7-segment decoder. The count is enabled for the ‘Counter Module’. As soon as the count reaches 10(“1010”) the next state becomes EWAmber. 
### EWAmber 
Switches EW lights to Amber and starts a countdown from 3 to 1. The EW lights turn to amber while the NS lights remain red. The count and display are both still enabled and as the count reaches 13(“1101”) the next state is assigned to EWRedSafety.
### EWRedSafety 
Makes sure both lights are red as safety consideration before switching to next state. Both lights are turned red. The count is still enabled and once it reaches 15(“1111”) it can change its state to two different states. It switches to NSPed if NS pedestrian memory is stored, if not it changes to NSGreenMin.
### NSGreenMin 
Holds the NS lights as green for a short duration(9s). In this state the EW lights have been turned red and NS lights are now green. Count is enabled (9 to 1) and the display is on. When the count reaches 9 the next state is set to NSGreenIdle.
### NSPed
Turns on the walk/pedestrian light for a short duration and blinks when the duration is about to end. The lights for NS are assigned as Ped (Pedestrian + EWgreen) and the EW lights are red. The count is enabled and the NS pedestrian memory is cleared, the display is also turned on. Blink is off for the first 5 seconds and is enabled for the next 5 seconds. The blink count from the ‘Counter Module’ determines how the light blinks. For every consecutive count the EW lights switch from Ped to Green and back to Ped (0 is Ped, 1 is green, 2 is Ped, and so on). Once the normal count reaches 9, the blink is disabled and the next state is allotted as NSGreenIdle.

Similar to above states, the NSGreenIdle, NSCountDown, NSAmber, NSRedSafety, EWGreenMin and EWPed states all work the same way with the obvious substitutions put in place. The traffic control module keeps cycling through these states throughout the operation of the system. Given below is the state transition diagram for the Traffic Control Module. 

![](https://raw.githubusercontent.com/baigsterinator9000/Traffic-Control-Module-Sem-3-/master/STD.png)

The ‘Delays’ are just the states repeating themselves after every 1 second.