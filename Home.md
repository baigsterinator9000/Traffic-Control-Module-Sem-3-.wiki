# Traffic Control Module Simulation Design
## Introduction
The project is meant to test the approach for designing and implementing a traffic control system for an intersection (Traffic Module) by using a field programmable gate array (FPGA) integrated circuit. The solution is implemented using VHDL and tested out through simulations and then through hardware, using the FGPA.

## Description
Design a traffic control algorithm for the given intersection in the Traffic Module, which includes 2 one-way traffic lanes and 2 pedestrian crossings on each lane. The intersection is labelled and can be used to represent the lane names. North-South(NS) and East-West(EW). 

### Design Criteria:
The conditions below are the given requirements of how the traffic control system should work in different scenarios.

![](https://raw.githubusercontent.com/baigsterinator9000/Traffic-Control-Module-Sem-3-/master/TrafficModule.PNG)

* The traffic should initially start off with EW Green light to be on for a long time. It shouldn’t change unless a change is desired.
* If a NS car is detected, the traffic lights cycle to green for that direction and hold the green light for a minimum duration.
* If a Pedestrian is detected before the green light is cycled or during the short hold, the walk light should turn on.
* If no more input is detected the light should maintain green for a long time for NS.

