moved to https://dvrk.readthedocs.io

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
