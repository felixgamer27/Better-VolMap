# Better VolMap
A macro to map combinations of volume buttons, originaly made by Watashi, improved by both Watashi and Felixgamer27, and then forked by Felixgamer27.
# History
VolMap was originaly created by Watashi with release 1.0 and 1.1.
Felixgamer27 made an improved 2.0 version, with support for long press.
Watashi then took the changes from 2.0, and added his own things for 2.5.
Watashi then released the 3.0 version, the last release of normal VolMap.
Felixgamer27 took the proyect and updated it to fit the better ecosystem, giving it the "better" name
# Usage
The VolMap engine has no setup or anything, it works right out of the box.
1. Press volume up + volume down (at the same time) to enter record mode.
2. Enter the button combination:
	- `u` --> volume up
	- `d` --> volume down
	-  `U` --> volume up (long press)
	-  `D` --> volume down (long press)
3. Press volume up + volume down (at the same time) to exit record mode
4. VolMap will change it's global variable to the combination you entered, triggering the corresponding macro
# Development
To make a macro using the VolMap engine as a trigger, just add a variable change trigger, with `🎛volmap` as the variable and the combination you want as the value.
If you plan to publish or share your macros, make sure to also share a version of VolMap.
# Contribution
Issues and pull request are welcome, please make sure to explain the change and make them small (one change at a time, not a whole new version in one pr)
