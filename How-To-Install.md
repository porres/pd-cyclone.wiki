-----------

Installing "Cyclone 0.3 alpha 1":

-----------

Cyclone 0.3 alpha 1 has been tested with Pd Vanilla 0.47-1, not guaranteed to work in any other version or in Pd Extended and Purr Data. You can download the relase from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (this is Pd's own external download manager, also known as the 'deken' plug-in).

-----------

It is best that you install cyclone by including it in one of the Standard Paths, according to your operating system. If you install it via Pd's external download manager ('deken'), this is usually taken care of. 

Please check this pdf document which has some useful information on how to install externals in general: [HOWTO Install and Load Externals in Pd (pdf)](https://sites.google.com/site/porres/Using%20Pd%20Externals.pdf?attredirects=0&d=1) 

-----------

So, after downloading the cyclone folder to one of the Standard Paths, you also need to add it to the "Path" so you can load externals automatically. 

You'll also have to install the "cyclone" library to load the non alphanumeric objects (which are: [!-], [!-~], [!/], [!/~], [!=~], [%~], [+=~], [<=~], [<~], [==~], [>=~] and [>~]).

If you don't add cyclone to your path and/or startup, you can still load cyclone with the [declare] object inside a patch to add the folder to the path (with [declare -stdpath cyclone]) or to add the library [declare -stdlib cyclone]. Check [declare]'s help file for more info on loading libraries.

-----------
