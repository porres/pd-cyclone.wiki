-----------

Installing "Cyclone 0.3 beta 2":

-----------

Cyclone 0.3 beta-2 has been tested with Pd Vanilla 0.47-1, not guaranteed to work in any other version of Pd-Vanilla. Cyclone 0.3 does not work in Pd Extended, but Purr Data includes the latest version from Cyclone already built in (find Purr Data releases at: https://github.com/agraef/purr-data/releases). To install it on Pd-Vanilla, you can compile from the source, download the compiled release from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (this is Pd's own external download manager, also known as the 'deken' plug-in).

-----------

It is necessary that you install cyclone by including it in one of the Standard Paths of Pd. This is important, otherwise some objects won't work! If you install it via Pd's external download manager ('deken'), this is usually taken care of. 

If you don't know what are Pd's Standard Paths for your operating system, please check this PDF document, which has this other useful information on how to install externals in general: [HOWTO Install and Load Externals in Pd (pdf)](https://sites.google.com/site/porres/Using%20Pd%20Externals.pdf?attredirects=0&d=1) 

-----------

So, after downloading the cyclone folder to one of the Standard Paths, you also need to add it to the "Path" (Preferences => Path), so you can load externals automatically. Once the cyclone path is added, you'll also have to install the "cyclone" library via startup (Preferences => Startup). This is a sub library containing the operators objects, which are: !- , !-~ , !/ , !/~ , !=~ , %~ , +=~ , <=~ , <~ , ==~ , >=~ and >~ 

You can also use the [declare] object to load the path and library locally on a patch, instead from Pd's preferences. For example, [declare -stdpath cyclone -stdlib cyclone] adds both the cyclone path and library. Check [declare]'s help file for more info on loading libraries.

-----------
