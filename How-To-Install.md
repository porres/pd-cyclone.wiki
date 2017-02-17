-----------

Installing "Cyclone 0.3 alpha 1":

-----------

Cyclone 0.3 alpha 1 has been tested with Pd Vanilla 0.47-1, not guaranteed to work in any other version or in Pd Extended and Purr Data. You can download the relase from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (also known as the 'deken' plug-in).

-----------

You need to install cyclone in the proper folder, according to your operating system, otherwise the documentation won't work properly. If you install it via Pd's external installer, this is usually taken care of. Please check this document which has some useful information on how to install externals in general http://puredata.info/docs/faq/how-do-i-install-externals-and-help-files

-----------

So, after downloading the cyclone folder, you also need to add cyclone to your path if you want to call the externals without the namespace prefix "cyclone/"

And you'll also have to install the "cyclone" library to load the non alphanumeric objects (which are: [!-], [!-~], [!/], [!/~], [!=~], [%~], [+=~], [<=~], [<~], [==~], [>=~] and [>~]).

-----------

If you don't add cyclone to your path and/or startup, you can still load cyclone with the [declare] object inside a patch to add the folder to the path (with [declare -stdpath cyclone]) or to add the library [declare -stdlib cyclone], check [declare]'s help file for more info on loading libraries.

-----------
