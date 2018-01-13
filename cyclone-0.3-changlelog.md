****Cyclone: A set of Pure Data objects cloned from Max/MSP****
- Cyclone expands Pure Data with objects cloned from Max/MSP. It thus provides some good level of compatibility between the two environments, helping users of both systems in the development of equivalent patches.

--------------------------------------------

<strong>About Cyclone 0.3</strong>

Current state release: cyclone 0.3 beta 2

Background: the original author abandoned cyclone in 2005 at version 0.1alpha55 and it was then incorporated and available in Pd-Extended, where it only a had a minor update in 2013 (0.1alpha56) - right before cyclone and Pd Extended altogether were abandoned. Under a new maintenance phase, "cyclone 0.2 beta" was released, still closely related to the latest '0.1alpha' releases. 

The cyclone 0.3 release is the major overhaul since its original initial phase (from 2002-2005) and includes:

- 1) Objects updated to the latest Max: Cyclone development starts in 2002 at the time of Max 4.0! This release includes updates from later versions of Max 4 up to the current latest version of Max (7.3.4 at the time of this writing).

- 2) New objects 

- 3) Completely rewritten documentation

- 4) Numerous bug fixes

Find detailed changelog below:

----------------------------------------------

<strong>Cyclone 0.3 Changelog</strong> (changes from the last versions in the 0.2beta stage):

<strong>A)</strong> Restoring the original cyclone's goal of Max/MSP compatibility in the project's 'readme'.

<strong>B)</strong> Restoring the 'cyclone' library, containing now the objects that used to be in the 'nettles' library from cyclone 0.2 - this was done because the operator objects included in it were a part of the cyclone library, which used to contain all objects in cyclone. The plan is to also include all objects in this library. A new [cyclone] external object loads this sub library.

<strong>C)</strong> Replacing the extra 2nd "threaded" argument introduced to [coll] in cyclone 0.2 because it breaks Max/MSP compatibility - the second argument now sets a functionality that was introduced in Max 4.0.8 for not searching for a file. The threaded feature is now set as an extra "attribute" (@threaded 0/1) and the threaded behaviour is now the default and the threaded feature is also being introduced to the dump method (as it is compliant to Max's behaviour). 

<strong>D)</strong> 48 New objects, including: 

-  5 Abstractions: [buffer~], [number~], [rect~], [saw~] and [tri~]

- 41 Compiled externals: [acosh], [asinh], [atanh], [atodb], [atodb~], [biquad~], [bitsafe~], [cascade~], [cross~], [dbtoa], [dbtoa~], [degrade~], [downsamp~], [equals~] **, [filtercoeff~], [freqshift~], [gate~], [greaterthan~] **, [greaterthaneq~] **, [hilbert~], [join], [lessthan~] **, [lessthaneq~] **, [listfunnel], [loadmess], [modulo~] **, [notequals~] **, [pak], [phaseshift~], [plusequals~] **, [pong], [rdiv] **, [rdiv~] **, [rminus] **, [rminus~] **, [round], [round~], [scale], [scale~], [selector~], [thresh~], [trunc~] and [unjoin].

** These are alphanumeric versions of the objects in the cyclone sub-library, which contains non-alphanumeric objects:  ==~ - !=~ - <~ - <=~ - >~ - >=~ - !-~ - !/~ - %~ - +=~

<strong>E)</strong> Updated objects (59 Objects affected), including:

- 7 objects that were updated to include only missing functionalities from Max 4 - as some functionalities introduced after Max 4.0 were never reflected into cyclone. Because cyclone has long been considered a Max 4 compatible library, such missing functionalities may also be considered as "bugs":
	- [anal] - Max size increased to 16384
	- [substitute] - 1st only mode
	- [mousestate] - mode 1 and 2
	- [onebang] - 'stop' method / input for anything / right outlet
	- [slide~] - reset / slide_up / slide_down methods
	- [funbuff] - clipboard operations
	- [vectral~] - size / clear messages

- 52 objects that were updated to current Max's version; +=~ (alias of [plusequals~]) - [acos~] - [acosh~] - [asin~] - [atanh~] - [average~] - [bitand~], [bitnot~], [bitor~], [bitshift~], [bitxor~], [buffir~], [capture] *, [cartopol], [change~], [coll] *, [count~], [counter], [curve~], [cycle~], [decode], [delay~], [deltaclip~], [fromsymbol], [funnel], [linedrive], [matrix~], [maximum], [midiformat], [midiparse], [minimum], [minmax~], [mousefilter], [mtr], [offer], [overdrive~], [peak], [play~], [poltocar], [pong~], [record~], [scope~], [snapshot~], [spike~], [spray], [sustain], [tosymbol], [trapezoid~], [triangle~], [trough], [uzi] * and [wave~].

*Objects that also required updates from Max 4: [capture] - input for anythings; [coll] - renumber2 method / 2nd argument; [uzi] - 2nd argument.


<strong>F)</strong> Assorted Fixes (61 Objects affected), including:
- 32 objects that were also updated or will be updated:
	- [comment] - (not yet updated, not ready yet) - improved the issue of not rendering the same in different platforms (still buggy)
	- [seq] - (not yet updated, not ready yet) start message needed to restart sequence (still has known bugs to be fixed)
	- [mousefilter] - it wasn't filtering on the click moment
	- [average~] - fixed argument to actually set maximum size, change size clears the buffer
	- [bitand~] - fixed for 64 bits & fixing the secondary inlet behaviour
	- [bitor~] - fixed for 64 bit & fixing the secondary inlet behaviour
	- [bitxor~] - fixed for 64 bit & fixing the secondary inlet behaviour
	- [bitnot~] - fixed for 64 bits
	- [bitshift~] - fixed for 64 bits
	- [offer] - y values are only int
	- [funbuff] - no output on 2nd inlet for find method / floats converted to int on input / set shouldn't clear contents / got rid of useless "reduce" and inexisting method
	- [slide~] - fixed the output reaching the target 
	- [coll] - (not ready yet) input order, 3rd outlet bang, insert message 
	- [counter] - fixed starting value / 4th inlet bang behaviour / setmin message / current and ancient mode / maximum count value / min-max args in any order / state method in all inlets / behaviour when max < min
	- [mtr] - input for anythings
	- [sustain] - input methods, order of flushing noteoffs
	- [funnel] - fixed the bang method
	- [uzi] - fixed the default arg
	- [curve~] - fixed factor (argument/3rd inlet) & max truplets
	- [scope~] - several bug fixes (ike many default values; subpatch freeze bug; x/y mode: 		crash/freeze in 64bits and lines instead of points - aded y mode only, added drawstyle, 		added properties windows!
	- [count~] - fixed the min message, set message and 2nd inlet 
	- [spike~] - fixed the time resolution (it was off by one sample)
	- [linedrive] - default args, clip output values
	- [+=~] - fixed the float input bug / outputs 0 when signal not connected
	- [pong~] - wrapping bug fix 
	- [buffir~] - fixed weird behaviour on 64 bits
	- [record~] - fixed the output, the reset/append messages and number of channels
	- [cycle~] - fixed the DSP reset, made the cosine table symmetric & some bugs with wrapping through the table
	- [matrix~] - fixed list input bug (was updating gain arg) 
	- [minmax~] - fixed the way it is reset and no signal input behaviour
	- [wave~] - fixed number of channels	
	- [play~]  - fixed number of channels

- 29 objects that did not need updates:
	- [!/] - div by 0 is now 0
	- [cartopol~] - fixed the behaviour for no input for 1st inlet
	- [poltocar~] - fixed the behaviour for no input for 1st inlet
	- [buddy] - fixed the bang method
	- [bondo] - fixed the symbol method/selector
	- [cycle] - fixed the symbol method/selector
	- [capture~] - fixed data display
	- [rampsmooth~] - fixed the bug where it was extrapolating the value for 1 sample, allowed the update of ramp values while the ramp is still running.
	- [kink~] - fixed restrains for argument
	- [rand~] - neg input becomes 0, workaround to allow max freq input = sample rate;
	- [click~] - max setable size to 256
	- [index~] - fixed the input channel clipping
	- [line~] - max pair to 128
	- [past] - bugs with list behaviour
	- [sprintf] - added missing 'symout' argument, fixed behaviour without arguments, not allowing bangs in secondary inlets, fixed the output for %ld and negative inputs
	- [pv] - got rid of annoying error with [send] sharing the same name, made it instantiate without arguments
	- [train~] - now when width is "0" it has a pulse of 1 sample, and a pulse of "n-1" samples for width = 1 / also improved the way phase onset actually works
	- [poke~] -  fixed to automatic redrawing
	- [allpass~] - default max delay to 10ms - / corrected the filter formula -allow blow ups
	- [comb~] - default max delay to 10ms / allowing blowups / corrected the filter formula
	- [teeth~] - newly written object based on the new rewrite of [comb~], adding full compatibility/functionality to the external and fixing bugs - this object was introduced in alpha57 as an abstraction by porres and made into a compiled object in 0.2beta2
	- [lookup~] - max table size is array's size, added linear interpolation
	- [onepole~] - default args
	- [thresh] - fixed input message types and errors
	- [append] - fixed useless inlet bug
	- [sampstoms~] - float input now reflects on signal output
	- [mstosamps~] - float input now reflects on signal output
	- [asin] - removed protection against nan (was unchecked)
	- [acos] - removed protection against nan (was unchecked)

<strong>G)</strong> Objects' names to lowcase by default and avoiding nameclash  [17 Objects affected]: [line~], [scope~], [uzi], [borax], [bucket], [decode], [histo], [peak], [trough], [clip], [pow~], [clip~], [snapshot~], [table], [mousestate], [togedge] and [append]

<strong>H)</strong> Fixing proper input types for signal objects (mostly not allowing float input in main signal input), 64 objects affected: non-alphanumeric objects **, [acos~], [acosh~], [allpass~], [asin~], [asinh~], [atan~], [atan2~], [atanh~], [avg~], [bitand~], [bitor~], [bitxor~], [buffir~], [capture~], [cartopol~], [click~], [clip~], [comb~], [cosh~], [cosx~], [curve~], [delay~], [delta~], [deltaclip~], [edge~], [frameaccum~], [framedelta~], [index~], [kink~], [lookup~], [lores~], [matrix~], [minmax~], [maximum~], [minimum~], [onepole~], [peakamp~], [phasewrap~], [pink~], [poltocar~], [pow~], [rampsmooth~], [reson~], [sah~], [sinh~], [sinx~], [slide~], [spike~], [svf~], [tanh~], [tanx~], [vectral~], [wave~] and [zerox~]

* ** non-alphanumeric objects are: ==~ - !=~ - <~ - <=~ - >~ - >=~ - !-~ - !/~ - %~ - +=~

<strong>I)</strong> replaced the [output~] abstraction by an extra named [out~], borrowed from the "else" library. Another object borrowed from "else" is [setdsp~]. Objects [abs~] and [log~] were deleted because now vanilla also has these objects with the exact same function/behaviour, so they became redundanct.  

<strong>J)</strong> Completely rewritten and redesigned documentation, solving numerous issues/mistakes (still in progress)

———————————————————————————————————————————

<strong>In progress for cyclone 0.3 (which is currently in "beta stage"):</strong>

- High priority for final release:
   - Finish fixing and updating objects - still outdated objects are: [comment], [seq], [table] and [zl].
   - Finish revising and rewriting the whole documentation (yet to include meta and related objects)

- Low priority (a final release can be made available before this is complete. If so, remaining items will go to the next 0.4 version's To Do list)
   - Work on known bugs (not all known bugs might be fixed by the 0.3 release)
   - Finish working on some of the new objects that aren't ready yet (such as [filtercoeff~] / [cascade~] and others) or remove them from the 0.3 release
   - Finish cleaning up and reorganizing the new build system

-------------------------------------------------

<strong>To do for the next release (cyclone 0.4):</strong>

- Make buffer~ / rect~ / tri~ / saw~ and number~ as compiled externals instead of abstractions
- Make it all into a single binary pack / boilerplate / object / library
- Create a new [transport] object for dealing with max time format
- create other objects such as: vst~ / audiounits~ / filterdesign / matrixctrl / tapin~ / tapout
- Deal with other remaining items from the "low priority" list in cyclone 0.3 "in progress" list
- Keep fixing bugs

--------------------------------------------------

<strong>Changelog of earlier versions:</strong> (0.1-alpha50 to 0.1-alpha57 and 0.2-beta1)

https://github.com/porres/pd-cyclone/blob/master/maintenance/changelog.txt