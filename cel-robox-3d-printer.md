### Quick Start Guide
This quick guide assumes the user already has a design in the correct file format (*.stl) already, and has access to the CEL Automaker software.

First, make sure the printer and computer are both powered up and warmed up **before** opening the Automaker software.  If not, please run the start-up proceedure (below).

After starting the software you will need to load the design into the program, this may be either from a USB stick, a recently downloaded design in the PC you are using, or via the Hackspaces file share.  To load the file, locate and click the **+** symbol at the top of hte interface next to the **Printer Status Tab** (pictured below).


After a few moments (or a few clicks of the + symbol), a new tab will open up named **Layout** and will automatically become the active pane.  At the bottom of the screen you will see the interface (pictured below).  To load a design from USB stick or from the File Share, click the **Add Model** button, otherwise click the **From Cloud** button and browse the online catalogue for a design.  Once your design is loaded and the model will appear in the centre of the screen, click the **To Settings** button to proceed.


On the settings page you will be presented with a panel with several options (pictured below) and a cost which will vary depending on what options you will need in order to create a successful print.


### Options (A brief explanation)

**Radio Buttons**

**Draft:**  Lowest quality, good for faster prints.  Rougther finish will likely require work with hand tools (depending on object).

**Normal:**  Reasonalbe quality depending on object, x2-x3 longer print times compared to draft.  Smoother finish compared to draft, some small work required with hand tools (depending on object).

**Fine:**  Highest quality, slowest time to print (up to 6 times longer than draft).  Smoothest finish, little if any work required with hand tools to clean up a print (depending on object).

Next to each option are three sets of numbers; the time to print at each setting, the estimated weight of material used, and the estimated cost of the print based on the weight of the material used.

**Custom:**  Advanced setting, used only when the file in question requires specific settings and materials to be printed.  **For complex objects only.**

Some objects will have gaps, arches or other empty areas underneath solid areas (Consider the shape of the Letter F, one long block and two segments jutting out from the halfway and top).  To print objects with gaps and open hollows correctly, the print will require **Supports** if none are present in the design (to be broken away once the print is finished, further information below).  Further more, some larger/thinner designs may require a stabalising bed known as a **Raft** in order to print properly, whilst taller objects  may require a **Brim**, both designed by the program to provide stability and prevent warping or distortions during longer prints (especially those requiring many hours).

The final selection is a large slider indicating the objects **Fill**, an internal lattice-work that allows the objects to remain light yet robust and damage resistant.  The objects fill ratio will depend on a mixture of its **Size, Shape and Use** and will require some guess work and estimation.  A good rul of thumb is somewhere between 20-40%, though objects that are to be put under any strain will require a minimum of 60% fill density.

Once your selections are made, press the **Make** button in the bottom right hand side of the screen and follow the onscreen instructions.  Print times may take a period of hours so it is advised that you arrange with an organiser to keep an eye on your print if you have to leave the space during this time.

### Trouble Shooting  
**Entering Gcodes**  
To enter a gcode go to [Status] [Head] 
 
**Stuck Filament**  
To force eject stuck filament enter the GCode _M121E_ 

**Open Door** (Emergency Only)
To force the door t open during a failed print enter the GCode _G37S_

**Force Load Filament**
Use when filament does not seem to be loading correctly, GCode _G38E5_

**Force Pause**
Forces the printer to pause its current task until another GCODE is issued, GCode _M84_

**Resume after Force Pause**
Resume the print job using _G0_ or _G1_

###Model Sources
[http://www.yeggi.com/](http://www.yeggi.com/)  
[http://www.thingiverse.com/](http://www.thingiverse.com/)  
