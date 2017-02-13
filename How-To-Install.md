Installing "Cyclone 0.3 alpha 1":

Cyclone 0.3 alpha 1 has been tested with Pd Vanilla 0.47-1, not guaranteed to work in any other version or in Pd Extended and Purr Data. You can download the relase from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (also known as the 'deken' plug-in).

You must then download the cyclone folder to the proper externals folder:

   - In Mac OS
         - Find your Pd app, usually in "Applications" and put the cyclone folder into the "extra" folder inside the application contents. It should be something like:
              - Applications/Pd-0.47-1.app/Contents/Resources/extra
              - or Applications/Pd-0.47-1-64bit.app/Contents/Resources/extra

   - 23 objects that did not need updates:
	- [!/] - div by 0 is now 0
	- [cartopol~] - fixed the behaviour for no input for 1st inlet
	- [poltocar~] - fixed the behaviour for no input for 1st inlet
	- [capture~] - fixed data display
	- [rampsmooth~] - fixed the bug where it was extrapolating the value for 1 sample (still has another known bug to be fixed).
	- [kink~] - fi