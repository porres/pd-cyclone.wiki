-----------

Installing "Cyclone 0.3 beta-2":

-----------

Cyclone 0.3 beta-2 has been tested with Pd Vanilla 0.47-1, not guaranteed to work in any other version of Pd, in Pd Extended or Purr Data. To install it on Pd-Vanilla, you can compile from the source, download the compiled release from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (this is Pd's own external download manager, also known as the 'deken' plug-in).

-----------

It is necessary that you install cyclone by including both it and its containing folder to the path. You'll also have to install the cyclone's single binary pack via startup (Preferences => Startup). This is a sub library containing the operators objects.
These are: !- , !-~ , !/ , !/~ , !=~ , %~ , +=~ , <=~ , <~ , ==~ , >=~ and >~ 

You can also use the [declare] object to load the sub library, given that cyclone is loaded in the path - as in [declare -lib cyclone]. Check [declare]'s help file for more info on loading libraries.

-----------
