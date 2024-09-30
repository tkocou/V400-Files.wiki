Setting up a new material profile takes a number of steps to 'dial in' the parameters for a clean print. With a new spool of filament, do this: [Filament Tip](https://github.com/tkocou/V400-Files/wiki/Filament-tip)

Your V400 printer should have all the basic calibrations completed.

In Orca slicer:

Find a material profile similar to the type of filament you have. Edit the profile & adjust the min - max printing temperatures to match your new filament. Calculate the mid-point of that temperature range and adjust the First layer temperature and Other layers temperature. Write down the Flow Ratio setting. Save the profile.

With the profile set so far, next part of the tweaking will involve some printing to determine the flow rate. The flow rate setting is important as other settings depend on this setting being correct. File -> New Project. Answer No or Discard to pop-up windows. Now select the new material profile. 