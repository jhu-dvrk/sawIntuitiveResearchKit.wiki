# Introduction

To use the Si SUJ, you will need two new type of boards on top of the 4 dVRK-Si controllers:

* 5 dESSJ custom boards to replace the ESSJ in the SUJ itself.  **Do not trash the existing ESSJ boards, we might be able to provide support for these later on.  They have better analog to digital converters than the Arduino based dESSJ.**  Four of these boards are located on the SUJ arm, under a small metal cover.  For the dVRK, we use a fifth board at the base of the SUJ for the linear potentiometers in the column.  The 4 replacement boards in the SUJ arms are pass-through for the LVDS communication between the arm and the controller (FireWire B physical connector, not a real FireWire port).  For the SUJ's analog potentiometers, we use an Arduino with Bluetooth Low Energy (BLE) to communicate with the PC.  For the Bluetooth connection to work, do not put the metal covers back.  You might also want to run a long USB cable close to the SUJ and plug a Bluetooth adapter.  There 3 different uses for the dESSJ:
  * For the ECM, PSM1 and PSM2: use both LVDS connectors and 3 potentiometer connectors (J4, J5 and J6) as well as power
  * For the PSM3: use both LVDS connectors and 4 potentiometer connectors (J4, J5, J6 and J7) as well as power
  * For the 5th dESSJ: there is no LVDS but you need to connect the "z axis only" to the potentiometer cable from the SUJ column.  The board must be powered using a micro USB connected to the Arduino board on the dESSJ

   <a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/SUJ-dESSJ-clear-cover-labeled.jpg"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/SUJ-dESSJ-clear-cover-labeled.jpg" width="500"></a>

* 4 dSIB adapter boards, one for each dVRK-Si controller.  These boards are plugged between the dVRK Si controllers and the original cables coming at the base of the SUJ column.  These boards allow us to re-use the internal cables in the SUJ arms.  The cables coming from the column are unfortunately very short so you will have to remove the cover on the back of the SUJ as well as most of the existing electronics at the base of the patient cart.  The dSIB boards are also used to power the SUJ brakes.

   <a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/Si-controllers-SUJ-front-labeled.jpg"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/Si-controllers-SUJ-front-labeled.jpg" width="750"></a>

   <a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/Si-controllers-SUJ-back-labeled.jpg"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/Si-controllers-SUJ-back-labeled.jpg" width="750"></a>


We strongly recommend to put labels everywhere to avoid confusing cables, controllers and boards.  The labels should have the arm name and, when needed, the arm serial number as well as the MAC address of the dESSJ board (see Bluetooth section below).
 
<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/PSM-Si-label-labeled.jpg"><img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/patient-cart-si/PSM-Si-label-labeled.jpg" width="300"></a>

# dESSJ firmware

The boards should come pre-programmed.  If they're not programmed or you need to upgrade the firmware, please see https://github.com/jhu-dvrk/dESSJ-firmware

# Bluetooth configuration

You first need to make sure you have a Bluetooth adapter on your PC and said adapter is turned on.  You can use GUI tools for this or the command line tool `hciconfig`.  To test the dESSJ itself, you can use the `bluetoothctl` command line tool.  These tools are also useful to find the MAC address of each dESSJ board.  We recommend to power the controllers one by one so you can clearly identify with dESSJ BLE MAC address correspond to which arm.  Then write down each MAC address and stick a label with the last 4 characters of the MAC address on each SUJ arm.

## `hciconfig`
* `hciconfig` list all Bluetooth adapters.  In the examples below, `hci0` identifies the Bluetooth adapter found
* `sudo hciconfig hci0 down` to stop Bluetooth
* `sudo hciconfig hci0 up` to start Bluetooth

## `bluetoothctl` command line examples
* `bluetoothctl list` to figure out if the computer has a Bluetooth adapter
* `bluetoothctl devices` to list devices found.  For SUJ,  `bluetoothctl devices| grep -i suj`.  Then note the MAC Address (Media Access Control Address) for the Arduino board on the dESSJ
* `bluetoothctl info 68:7E:57:32:FD:63` to get info.  UUID info is defined in ino (Arduino program)
* `bluetoothctl connect 68:7E:57:32:FD:63`

## `bluetoothctl` interactive shell
Start `bluetoothctl`.  When using `bluetoothctl` shell, note that autocomplete works very well.
* `devices` to list available BT devices and find UUID
* `connect 68:7E:57:32:FD:63`, the MAC address will differ (but autocomplete helps)
* `info 68:7E:57:32:FD:63`, not required but will provide more data re. the Arduino BLE
* `menu gatt`
* `list-attributes` to see all attributes
* `select-attribute /org/bluez/hci0/dev_68_7E_57_32_FD_63/service000a/char000b`, the service name will differ based on the MAC address
* `read` should return the binary result as well as the human readable string.  You can repeat this command multiple times or you can use `notify on` and `notify off` to get new values automatically
* `back` to get back to previous menu
* `disconnect 68:7E:57:32:FD:63` to disconnect

# SUJ configuration file

To create your own configuration file, copy the file used at JHU: `suj-si.json`.  It can be found in the `dvrk_config_jhu/jhu-daVinci-Si` directory.  The first step is to set the MAC address of each dESSJ.  The second stop is to calibrate the SUJ potentiometers (see script `dvrk_calibrate_suj.py` in ROS package `dvrk_python`).  The SUJ calibration relies on the joint limits, i.e. you will have to move each joint to its minimum and maximum limits.  The potentiometer readings are fairly slow so make sure you stay a the position limit for a second or so.