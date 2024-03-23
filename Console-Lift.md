# Introduction

On the daVinci Classic (aka Standard) and S, the HRSV (High Resolution Stereo Video) can be moved up and down to adjust to the height of the user.  Some dVRK groups have received the surgeon console, some times as-is and some other times gutted from their electronics.

# Original electronics

If you still have the original electronics, you can simple plug the daVinci console and power it.  Then you can use the two black buttons somewhat hidden on the left side of the arm rest.

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/console/console-lift-original-labeled.jpg">
<img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/console/console-lift-original-labeled.jpg" width="750"></a>

# dVRK solution

If you don't have the original electronics or simply don't want to power the surgeon's console, you can create a simple motor controller.  For this you will need:
* A power supply, ideally providing 24V DC.  We used an old laptop power supply.
* A PWM motor controller, ideally adjustable so you can drive the lift up AND down.  We used the following from Amazon but there are tons of alternatives: https://www.amazon.com/EPLZON-Controller-Adjustable-Electric-Regulator/dp/B0BVBKDY1Q/

First connect your power supply output to the input of the PWM motor controller.   Then connect the output of the motor controller to the motor lift.  You can find the motor under the HRSV.  The motor cables goes towards the back of the surgeon's console using a pass-through. 

<a href="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/console/console-lift-dVRK-labeled.jpg">
<img src="/jhu-dvrk/sawIntuitiveResearchKit/wiki/assets/console/console-lift-dVRK-labeled.jpg" width="750"></a>

