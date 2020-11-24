-----------

Installing Cyclone 0.5-5:

-----------

Cyclone 0.5-5 does not work in Pd Extended or Purr Data and needs at least Pd 0.51-0. To install it on Pd-Vanilla, you can compile from the source for the current bleeding edge last state, download one of the more stable compiled releases from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (this is Pd's own external download manager, also known as the 'deken' plug-in).

-----------

Before installing cyclone, make sure the cyclone folder is included in a folder that Pd searches for, such as ~/Documents/Pd/externals - this is what people normally do anyway and what Pd suggests (since version 0.48).

You need to install cyclone by loading it in the startup: go to "Preferences => Startup", then click "New", type "cyclone" and hit ok. Next time you restart Pd, the cyclone library binary will be loaded. 

The cyclone binary loads the operators objects - which are: !- , !-~ , !/ , !/~ , !=~ , %~ , +=~ , <=~ , <~ , ==~ , >=~ and >~ - and also add's cyclone's path to Pd's preferences, so you can load the other objects from cyclone which are separate binaries or abstractions. But note that this doesn't guarantee search priority. Alternatively you can add cyclone's path in "Preferences => Path".

You can also use the [declare -lib cyclone -path cyclone] in a patch to load the library and guarantee search priority, if you don't want to always have cyclone loaded when Pd starts.

The library binary can also be instantiated as an object, which prints information of the library and outputs its version.