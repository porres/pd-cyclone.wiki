Installing "Cyclone 0.3 alpha 1":

Cyclone 0.3 alpha 1 has been tested with Pd Vanilla 0.47-1, not guaranteed to work in any other version or in Pd Extended and Purr Data. You can download the relase from https://github.com/porres/pd-cyclone/releases or simply use the "find externals" option in the Help menu of Pd vanilla (also known as the 'deken' plug-in).

You need to install cyclone in the proper folder, according to your operating system, otherwise the documentation won't work properly and some objects won't work as well or will cause name clashes with vanilla objects. 

Then you also need to add cyclone to your path if you want to call the externals without the namespace prefix "cyclone/" and you'll also have to install the "cyclone" library to load the non alphanumeric objects (which are: [!-], [!-~], [!/], [!/~], [!=~], [%~], [+=~], [<=~], [<~], [==~], [>=~] and [>~]).

After you download and have the cyclone folder, these are the steps you need to follow:

--------------

<strong>In Mac OS:</strong>

- First: Put the cyclone folder in the right place:
	- Find your Pd app, usually in "Applications", right click on it and chose "Show package contents". Now you can navigate on its folders and go to "Resources". Next, find the "extra" folder and put the cyclone folder in there! The complete path should look something like this:
        - Applications/Pd-0.47-1.app/Contents/Resources/extra/cyclone
        - or Applications/Pd-0.47-1.app/Contents/Resources/extra/cyclone


- Second: Create an alias so you can easily add the folder to the path:
	- Select the cyclone folder inside the extra folder of your Pd app, right click and select "Make Alias"
	- This creates an alias folder that you can move somewhere convenient, like your Desktop for instance.

- Third: add the cyclone folder to the Path:
	- Go to Pd's preference menu
	- Chose "Path"
	- Click on "New"
	- Navigate to your alias folder, double click on it to select it
	- The path to cyclone's folder should be listed now, hit OK and you're done

- Fourth: Install the cyclone library:
	- Go to Pd's preference menu
	- Chose "Startup"
	- Click on "New"
	- Type "cyclone" and click ok
	- The cyclone library should be listed now, hit "OK" and you're done

-----------

<strong>In Windows:</strong>

- First: Put the cyclone folder in the right place:
	- Find your Pd application where you installed it, like "program files". Inside the Pd folder, go to "extra" and put the cyclone folder in there! The complete path should look something like this:
        - C:\Program Files (x86)\Pd\extra\cyclone

- Second: add the cyclone folder to the Path:
	- Go to Pd's preference menu
	- Chose "Path"
	- Click on "New"
	- Navigate to where you put the cyclone folder, select it and click "OK"
	- The path to cyclone's folder should be listed now, hit "OK" and you're done

- Third: Install the cyclone library:
	- Go to Pd's preference menu
	- Chose "Startup"
	- Click on "New"
	- Type "cyclone" and click "OK"
	- The cyclone library should be listed now, hit "OK" and you're done


-----------

<strong>In Linux:</strong>

- First: Put the cyclone folder in the right place:
	- Find the "pd-externals" folder in your home and put the cyclone folder in there

- Second: add the cyclone folder to the Path:
	- Go to Pd's preference menu
	- Chose "Path"
	- Click on "New"
	- Navigate to pd-externals/cyclone, select it and click "OK"
	- The path to cyclone's folder should be listed now, hit "OK" and you're done

- Third: Install the cyclone library:
	- Go to Pd's preference menu
	- Chose "Startup"
	- Click on "New"
	- Type "cyclone" and click "OK"
	- The cyclone library should be listed now, hit "OK" and you're done

-----------

If you don't add cyclone to your path or startup, you can still load cyclone with the [declare] object inside a patch to add the folder to the path (with [declare -stdpath cyclone]) or to add the library [declare -stdlib cyclone], check [declare]'s help file for more info on loading libraries.
