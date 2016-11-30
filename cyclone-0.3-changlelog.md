<strong>Cyclone: A set of Pure Data objects cloned from Max/MSP</strong>
- Cyclone expands Pure Data with objects cloned from cycling74's Max/MSP. It thus provides some level of compatibility between the two environments, helping users of both systems in the development of equivalent patches.

--------------------------------------------

<strong>About Cyclone 0.3:</strong>
- Based on 4.0 at first, Cyclone was originally developed from 2002 to 2005. This was in the Max 4 era, but development in Max 4 went up to 2007 and some features in Max 4 never made into cyclone. 

- In Cyclone 0.3, we’re mainly updating the library to include missing functionalities from Max 4 and updates from Max 5+ versions - up to the current latest version of Max 7 (Max 7.3.1 when last checked). 

- We're also adding new objects and completely rewriting the documentation, besides searching for bugs and fixing them as usual.

----------------------------------------------

<strong>Cyclone 0.3 Changelog</strong> (changes from version 0.2beta1):

Changes according to the last commits on this repository (still in constant change) in respect to Cyclone 0.2beta1 - the current version at the time of the forking.

<strong>A)</strong> Restoring the cyclone library, but only including the subset of 12 non-alphanumeric objects (also known as ‘nettles'), which are: 
- [!-], [!/], [==~], [!=~], [<~], [<=~], [>~], [>=~], [!-~], [!/~], [%~] and [+=~]

<strong>B)</strong> 45 New objects: 
- Compiled externals: [acosh], [asinh], [atanh], [atodb], [atodb~], [biquad~], [bitsafe~], [cascade~], [cross~], [dbtoa], [dbtoa~], [degrade~], [downsamp~], [equals~] *, [filtercoeff~], [freqshift~], [gate~], [greaterthan~] *, [greaterthaneq~] *, [hilbert~], [join], [lessthan~]*, [lessthaneq~] *, [loadmess], [modulo~] *, [notequals~] *, [pak], [phaseshift~], [plusequals~] *, [pong], [rdiv] *, [rdiv~] *, [rminus] *, [rminus~] *, [round], [round~], [scale], [scale~], [selector~], [thresh~] and [trunc~]

*Alphanumeric versions of objects in the cyclone library

-  Abstractions: [number~], [rect~], [saw~] and [tri~]

<strong>C)</strong> 50 Objects Updated to Max5+ (up to 7.3.1): [+=~], [acos~], [acosh~], [asin~], [atanh~], [average~] , [bitand~], [bitnot~], [bitor~], [bitshift~], [bitxor~], [buffir~], [cartopol], [change~], [coll], [count~], [counter], [curve~], [cycle~], [decode], [delay~], [deltaclip~], [fromsymbol], [funnel], [log~], [matrix~], [maximum], [midiformat], [midiparse], [minimum], [minmax~], [mtr], [offer], [overdrive~], [peak], [play~],[poltocar], [pong~], [record~], [scope~], [snapshot~], [spike~], [spray], [sustain], [tosymbol], [trapezoid~], [triangle~], [trough], [uzi] and [wave~]:

- 4 control objects still remaining to be updated to Max5+ (for a total of 54 updated objects): [capture], [mousefilter], [table] and [zl].

<strong>D)</strong> Assorted Fixes (47 Objects affected), including:
- 25 objects that were also updated to Max5+:

	- [average~] - fixed argument to actually set maximum size, change size clears the buffer
	- [bitand~] - fixed for 64 bits, filtering denormals & fixing the secondary inlet behaviour
	- [bitor~] - fixed for 64 bit, filtering denormals & fixing the secondary inlet behaviour
	- [bitxor~] - fixed for 64 bit, filtering denormals & fixing the secondary inlet behaviour
	- [bitnot~] - fixed for 64 bits, filtering denormals
	- [bitshift~] - fixed for 64 bits, filtering denormals
	- [offer] - y values are only int
	- [coll] - input order, renumber2 method missing (still has known bugs remaining to be fixed)
	- [counter] - fixed starting value / 4th inlet bang behaviour / setmin message (still has known 	bugs remaining to be fixed)
	- [mtr] - input for anythings
	- [sustain] - input methods, order of flushing noteoffs
	- [funnel] - fixed the bang method
	- [uzi]: - fixed the ever missing 2nd argument & default arg
	- [curve~] - fixed factor (argument/3rd inlet) & max truplets
	- [scope~] - several bug fixes (ike many default values; subpatch freeze bug; x/y mode: 		crash/freeze in 64bits and lines instead of points - aded y mode only, added drawstyle, 		added properties windows!
	- [count~] - fixed the min message, set message and 2nd inlet 
	- [+=~] - fixed the float input bug / outputs 0 when signal not connected
	- [pong~] - wrapping bug fix 
	- [buffir~] - fixed weird behaviour on 64 bits
	- [record~] - fixed the output, the reset/append messages and number of channels
	- [cycle~] - fixed the DSP reset, made the cosine table symmetric & some bugs with wrapping through the table
	- [matrix~] - fixed list input bug (was updating gain arg) 
	- [minmax~] - fixed the way it is reset and no signal input behaviour
	- [wave~] - fixed number of channels	
	- [play~]  - fixed number of channels

- 22 objects that were up to date or not yet updated:
	- [mousefilter] - it wasn't filtering on the click moment (not yet updated)
	- [!/] - div by 0 is now 0
	- [funbuff] - find method
	- [cartopol~] - fixed the behaviour for no input for 1st inlet
	- [poltocar~] - fixed the behaviour for no input for 1st inlet
	- [anal] - Max size to 16384
	- [kink~] - fixed restrains for argument and signal input on 2nd inlet (?)
	- [rand~] - neg input becomes 0, workaround to allow max freq input = sample rate;
	- [click~] - max setable size to 256
	- [line~] - max pair to 128
	- [train~] - now when width is "0" it has a pulse of 1 sample, and a pulse of "n-1" samples 	for width == 1 - also fixed the way phase onset actually works.
	- [allpass~] - default max delay to 10ms - / corrected the filter formula -allow blow ups
	- [comb~] - default max delay to 10ms / allowing blowups / corrected the filter formula
	- [teeth~] - made teeth~ abstraction that was provided by porres and included in alpha57 into a compiled object based on the new rewrite of comb~, thus adding full compatibility/functionality to the external
	- [lookup~] - max table size is array's size, added linear interpolation
	- [onepole~] - default args
	- [append] - fixed useless inlet bug
	- [slide~] - added missing reset/slide_up/slide_down message methods, fixed reaching 		target outputs. 
	- [sampstoms~] - float input now reflects on signal output
	- [mstosamps~] - float input now reflects on signal output
	- [asin] - removed protection against nan (was unchecked)
	- [acos] - removed protection against nan (was unchecked)

<strong>E)</strong> Objects' names to lowcase by default and avoiding nameclash  [19 Objects affected]: [line~], [scope~], [uzi], [borax], [bucket], [decode], [histo], [peak], [trough], [clip], [abs~], [log~], [pow~], [clip~], [snapshot~], [table], [mousestate], [togedge] and [append]

<strong>F)</strong> Fixing proper input types for signal objects, (mostly not allowing float input in main signal input) [66 objects affected]: [==~ ], [!=~], [<~], [<=~], [>~], [>=~], [!-~], [!/~], [%~], [+=~], [abs~], [acos~], [acosh~], [allpass~], [asin~], [asinh~], [atan~], [atan2~], [atanh~], [avg~], [bitand~], [bitor~], [bitxor~], [buffir~], [capture~], [cartopol~], [click~], [clip~], [comb~], [cosh~], [cosx~], [curve~], [delay~], [delta~], [deltaclip~], [edge~], [frameaccum~], [framedelta~], [index~], [kink~], [log~], [lookup~], [lores~], [matrix~], [minmax~], [maximum~], [minimum~], [onepole~], [peakamp~], [phasewrap~], [pink~], [poltocar~], [pow~], [rampsmooth~], [reson~], [sah~], [sinh~], [sinx~], [slide~], [spike~], [svf~], [tanh~], [tanx~], [vectral~], [wave~] and [zerox~]

<strong>G)</strong> New redesigned [output~] abstraction

———————————————————————————————————————————

<strong>In progress for cyclone 0.3:</strong>

- High priority (a final release won’t be available until this is complete):
   - Finish updating remaining objects
   - Still revising and Rewriting the whole documentation (yet to include meta and related objects)
   - Still working on some of the new objects (such as [filtercoeff~] / [cascade~] and others)

- Low priority (a final release can be made available before doing this. If so, remaining items will go to the next 0.4 version)
   - Still working on some known bugs (although not all known bugs shall be fixed by the final release)
   - Make rect~ / tri~ and saw~ as compiled externals instead of abstractions
   - Cleaning up and reorganising the new build system
   - new objects: unjoin / tapin~ / tapout~ 
   - Think about cyclist, maxmode and other libraries (such as "hammer" for control objects and "sickle" for signal objects)

-------------------------------------------------

<strong>To do for the next release (cyclone 0.4):</strong>

- Create a new [buffer~]  object for handling multichannel and buffer~ related objects
- Create a new [transport] object for dealing with max time format
- create other objects such as: vst~ / audiounits~ / filterdesign / matrixctrl
- Make number~ as a compiled GUI external instead of an abstraction 
- Deal with other remaining items from the "low priority" list in cyclone 0.3 "in progess" list
- Keep fixing bugs

--------------------------------------------------

<strong>Changelog of earlier versions:</strong> (0.1-alpha50 to 0.1-alpha57 and 0.2-beta1)

https://github.com/porres/pd-cyclone/blob/master/maintenance/changelog.txt