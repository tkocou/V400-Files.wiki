### A confirmation about should the calibrations be with a room temperature print bed or with a heated print bed:


Although I was careful to do the Z Offset, Delta calibration and bed mesh calibrations at room temperature, my first layer was always too thin. Then I came across information which stated that these calibrations should be done with the print bed at the normal temperature which you would be printing at. <[https://github.com/Eyreon/FLsun-V400](https://github.com/Eyreon/FLsun-V400)>. Up to you if you want to try this.

_**If you choose to do the calibrations with a heated bed, be very careful not to hurt yourself.**_

So I re-calibrated the above mentioned calibrations with a heated bed.The first layer came out good, not thin like before. Probably the thermal expansion of the print bed caused the printing surface to rise thereby causing a thin first layer.

_**Some additional things to consider:**_

If you use Cura as your slicer, edit the printer setting - _Preferences -> Printers -> Machine Settings -> Start G-code_. If the following MACRO is missing (**BED_MESH_PROFILE LOAD=default**), add it between the _G28_ and _G1 F3000 Z1_ lines.

Close the extra Cura windows.

### Up to you if you want to try these following suggestions.

Also, edit the _printer.cfg_ file and change the following **[Probe]** settings: 

**Speed** - from the default of 10 to 5  << a slower probing speed helps with accuracy

**Samples** - From the default of 3 to 5  << More samples helps average out slight differences

In the **[bed mesh]** settings:

**mesh_pps** - from the default of 4,4 to 0,0

**round_probe_count** - from the default of 9 to  15  << again, more samples helps to average out the height measurements

Then click **Save and Restart**.

### Concerning the rotational_distance calibration  [https://github.com/phnxdrgn536/FLSun-v400/wiki/E-Steps](https://github.com/phnxdrgn536/FLSun-v400/wiki/E-Steps)

Instead of sending the listed **G1 E100 F100** command, use **G90 G1 E100 F100** instead. Adding the G90 insures that the extruder is using the absolute movement instead of the relative movement. The number of E-Steps with relative movement can vary. The absolute movement guarantees the same number of steps per rotation.

Second item to be aware of:

The hot-end temperature influences the accuracy of this calibration. Heat the hot-end to the normal temperature which you print at. Example: I normally print PLA at 215 C. Using the built-in PLA setting (which defaults to 210 C) gives me a different measurement than when I use 215 C. 

You may have to run this calibration a second or third time to "zero in" the correct rotational_distance number. _Unload_ and _Load_ new filament if necessary.

### Temperature menu:

The default temperature screen has both hot-end and build plate selected. You can select / deselect either item by tapping the appropriate icon. Thus you can deselect the build plate and only heat up the hot-end (or the other way around - build plate and not the hot-end).