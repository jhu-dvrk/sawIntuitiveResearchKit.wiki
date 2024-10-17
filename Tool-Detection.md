moved to https://dvrk.readthedocs.io

# Software

## Testing

You can test the hardware and firmware configuration using the command line tool `instrument` provided with the low level software (along `qladisp` in `AmpIO`).  The `instrument` program will dump the memory from the instrument in a text file.  Make sure you have an instrument properly seated in the sterile adapter before launching the program.
```
instrument [-pP] <board num>
```

## dVRK console configuration

This requires the dVRK stack rev 2.0 or higher.  In your PSM configuration file, you can set the tool detection to be manual, automatic or fixed:
```json
{
    "kinematic": "kinematic/psm.json",
    "tool-detection": "AUTOMATIC"
    // "tool-detection": "MANUAL"
    // "tool-detection": "FIXED",
    // "tool": "LARGE_NEEDLE_DRIVER:400006"
}
```
The different options for `tool-detection` are:
* `AUTOMATIC`: this will rely on the Dallas chip query
* `MANUAL`: when a tool is inserted, the user or application has to specify which tool to use.  This can be done using the Arm GUI with a drop down menu or using a programmatic interface (e.g. ROS topic).
* `FIXED`: fixed type of tool, i.e. there is only one type of tool used.  To change tool, you will need to stop the program, change the configuration file and restart the program.  The configuration file must then define the tool type using `tool`.  Tool definitions can be found in `share/tool`.  If the revision number is needed, it can be specified using `[]` (for example: `LARGE_NEEDLE_DRIVER:420006[12]`).
