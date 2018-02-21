-----------

Installing "Cyclone 0.3 beta-3":

-----------

Cyclone 0.3 beta-3 does not work in Pd Extended or Purr Data and needs Pd 0.48-1. To install it on Pd-Vanilla, you can compile from the source for the current bleeding edge last state, download one of the compiled releases from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (this is Pd's own external download manager, also known as the 'deken' plug-in).

-----------

You can install cyclone by including its path (for example: in "Preferences => Path"). You also need install the cyclone's single binary pack (named 'cyclone') via startup (Preferences => Startup) - This is a sub library containing the operators objects. These are: 
!- , !-~ , !/ , !/~ , !=~ , %~ , +=~ , <=~ , <~ , ==~ , >=~ and >~ 

You can also use the [declare] to load the sub library (as in [declare -lib cyclone]), given that cyclone's path is also loaded (via "Preferences => Path" or the [declare] object as well). Check [declare]'s help file for more info on loading libraries with it.

Finally, you can also load the library just by creating the [cyclone] object, see its help file for more details.

Note that you also need to include the folder where Cyclone is to the Pd's Paths, but this is what people normally do anyway and what Pd since version 0.48 directs you to do.

-----------
