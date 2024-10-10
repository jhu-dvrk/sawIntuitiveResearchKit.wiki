<!--ts-->
   * [da Vinci Classic Active Arm Controllers (MTM, PSM, ECM)](#da-vinci-classic-active-arm-controllers-mtm-psm-ecm)
      * [Exterior Connectors](#exterior-connectors)
      * [Internal Components](#internal-components)
         * [Custom Boards (PCBs)](#custom-boards-pcbs)
         * [Power Supplies](#power-supplies)
      * [Hardware modifications](#hardware-modifications)
   * [da Vinci Si Active Arms Controllers (PSM, ECM)](#da-vinci-si-active-arms-controllers-psm-ecm)
      * [Exterior Connectors](#exterior-connectors-1)
      * [Internal Components](#internal-components-1)
         * [Custom Boards (PCBs)](#custom-boards-pcbs-1)
         * [Power Supplies](#power-supplies-1)
   * [da Vinci Classic Setup Joint Controller](#da-vinci-classic-setup-joint-controller)
      * [Exterior Connectors](#exterior-connectors-2)
      * [Internal Components](#internal-components-2)
      * [Installation](#installation)
   * [LEDs](#leds)
      * [Power](#power)
      * [Cards A and B](#cards-a-and-b)

<!-- Added by: anton, at:  -->

<!--te-->

For all acronyms see [FAQ](/jhu-dvrk/sawIntuitiveResearchKit/wiki/FAQ).

# da Vinci Si Active Arms Controllers (PSM, ECM)

## Exterior Connectors
* One AC power connector, with on/off switch
* One SD card slot for the firmware and user applications
* Two connectors for the arm or dSIB-Si
  * D-sub for data (LVDS)
  * D-sub for motor power (10 lines for 7 motors and 3 brakes)
* Two FireWire connectors
* Two Ethernet connectors
* One 4 and one 5-pin safety chain connectors; see [ESTOP page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/ESTOP)

## Internal Components

Internally, a dRAC V3 controller box contains one FPGA/dRAC board set, a LED board, 2 power supplies (logic and motor).  The FPGA is mounted against the controller's front panel so we can use the FireWire and Ethernet ports directly.

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/controllers/drac-controller-diagram.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/controllers/drac-controller-diagram.png" width="500"></a>

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/controllers/drac-controller-layout.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/controllers/drac-controller-layout.png" width="500"></a>

### Custom Boards (PCBs)
* [Component versions](/jhu-dvrk/sawIntuitiveResearchKit/wiki/Board-Versions) by build/date.
* The FPGA design is open source and available on [GitHub](http://jhu-cisst.github.io/mechatronics/).
* The dRAC design is open source and available on [GitHub](https://github.com/jhu-dvrk/drac).
* The LED board design is open source and available on [GitHub](https://github.com/jhu-dvrk/dvrk-si-front-panel-led)

### Power Supplies

# da Vinci Classic Setup Joint Controller

The dVRK SUJ controller supports all the features available on the daVinci patient cart, i.e.:
* Read joint positions. The dVRK QLA has 4 analog to digital inputs so it reads the potentiometer values sequentially using a multiplexer.
* Release brakes.  The dVRK controller uses the linear amps of the QLA dedicated to motor control to release the brakes. 
* Lift PSM3.  The dVRK FPGA generates a PWM signal sent to the PWM power unit included on the dSIB.

For more details regarding the software features and configuration, see the [SUJ page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/SUJ).

## Exterior Connectors

* One AC power connector, with on/off switch
* 4 156-pin connectors (one per SUJ arm)
* Two FireWire connectors
* One Ethernet connector
* Two 5-pin safety chain connectors; see [ESTOP page](/jhu-dvrk/sawIntuitiveResearchKit/wiki/ESTOP)

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/suj/suj-controller-exterior.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/suj/suj-controller-exterior.png" width="500"></a>>

## Internal Components

Internally, each controller box contains one FPGA/QLA board set, one dSIB (da Vinci SUJ Interface Board), LED boards and 2 power supplies:
* 12V (50W) logic power supply that provides power to the FPGA board
* Brake power supply connected to the QLA (48V)

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/suj/suj-controller-interior.png"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/suj/suj-controller-interior.png" width="500"></a>>

## Installation

The dVRK SUJ controller should be mounted on the back of the vertical column of the patient cart.   The enclosure comes with 4 holes that should match existing screw holes on the column.  You should:
* Remove the existing plate
* Leave the 4 thin grey cables untouched (these are for the potentiometers measuring the up/down translations for the SUJ) 
* Use spacers between the column and the dVRK SUJ controller to prevent crushing the cables
* Connect the SUJ connectors.  There should be enough space below the controller to run the SUJ-PSM1 and SUJ-ECM cables under it.  ⚠️ **Do not use the very long cables that were originally used between the patient's cart and the surgeon's console, connect the SUJs directly to the dVRK SUJ controller!** 

  <a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/suj/suj-controller-mount.jpg"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/suj/suj-controller-mount.jpg" width="350"></a>

# LEDs

The dVRK controllers have LEDs grouped in different sections, Power and Card(s).

## Power

The power LED logic is controlled by the two boards mounted on the front panel of the controllers.  The details can be found on [WPI page from the ISI Research Wiki](https://research.intusurg.com/index.php/DVRK:GroupPages:WPI#User_Guides).
The LEDs are:
* Logic: power used for the FPGA board, i.e. on board computing/logic
* Rail A/B: power supplies used for motor control (see details above).  MTM controllers have two different motor power supplies so the Rail A and B LEDs are meaningful, PSM, ECM and SUJ controllers use a single motor power supply so the only meaningfull LED is Rail A.  Rail A/B, i.e. motor power, can be turned on/off using a PC and need the [safety chain](/jhu-dvrk/sawIntuitiveResearchKit/wiki/ESTOP) to be closed.

In general, the LEDs for power follow the following convention:
* Flashing Red - no power V<1V
* Solid Red - voltage present but too low, below VS_min
* Solid Green - voltage present, between VS_min & VS_max
* Solid Orange (Red & Green) - voltage present but too high, above VS_max

## Cards A and B

These LEDs replicate the LEDs from the QLA boards.

* The LEDs A/B (or C/D for the second card) are used to show that the firmware is fully loaded.  When the firmware is fully loaded both LEDs will go back and forth between red and green
* The LED MV is for Motor Voltage.  It should turn to green when motor power is requested
* The 8 LEDs (4 for Card A and 4 for card B) labelled either "Fault" (older controllers) or "Status" (recent controllers) turn red when an axis is powered.  When powered on, there should be 7 red LEDs for the MTM, PSM and ECM controllers and 4 for the SUJ controller.  With software version 1.7 and lower, there should be 8 red LEDs for MTM controllers
