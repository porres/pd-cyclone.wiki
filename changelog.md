#Cyclone 0.3-alpha-0 changelog:

**About the update:**

- The main focus in the upcoming release is to update 57 outdated objects in cyclone 0.2beta. Updating objects means including new functionalities present in newer versions of Max - since cyclone has been ever since its first release outdated to Max 4, this means any new functionality introduced from Max 5 to Max 7 (to be more precise: Max 7.2.5). 

- Another important goal is to add new objects to the library

- A scrutinous bug hunt and fixing is also going on for all objects (the ones not fixed right now will be listed for the future) - as well as a complete overhaul of the documentation.

                   ** Find below some things that have already changed **

--------------------

> Changed version from 0.2beta1 to 0.3-alpha-0

--------------------

> New redesigned [output~] abstraction

--------------------

> restoring the cyclone library: - Restoring original cyclone library  but only including the subset of non-alphanumeric objects, which are: - [!-], [!/], [==~], [!=~], [<~], [<=~], [>~], [>=~], [!-~], [!/~], [%~], [+=~]

--------------------

45 New objects, including:

> 12 New objects that are alphanumeric versions of the non alphanumeric objects loaded in the cyclone library:
- [rimuns] equivalent to [!-]
- [rimuns~] equivalent to [!-~]
- [rdiv] equivalent to [!/]
- [rdiv~] equivalent to [!/~]
- [notequals~] equivalent to [!=~]
- [modulo~] equivalent to [%~]
- [plusequals~] equivalent to [+=~]
- [equals~] equivalent to [==~]
- [greaterthan~] equivalent to [>~]
- [greaterthaneq~] equivalent to [>=~]
- [lessthan~] equivalent to [<~]
- [lessthaneq~] equivalent to [<=~]

> 29 compiled objects
- [downsamp~]
- [biquad~]
- [bitsafe~]: (was in Max 5, though not documented)
- [cascade~]: still incomplete
- [acosh]
- [asinh]
- [atanh]
- [atodb]
- [atodb~]
- [cross~]
- [dbtoa] 
- [dbtoa~] 
- [degrade~]
- [filtercoeff~]: still incomplete
- [freqshift~]
- [gate~]
- [hilbert~]
- [join]
- [loadmess]
- [pak]
- [phaseshift~]
- [round]
- [round~]
- [scale]
- [scale~]
- [selector~]
- [trunc~]
- [thresh~]
- [pong]: (introduced in Max 6)

> 4 abstractions
- [rect~]
- [saw~]
- [tri~]
- [number~]
  
--------------------

44 Updated Objects, including:

- 1 Partially Updated:
> [delay~] - (related to Max 4) added maxsize message from Max 5

- 40 Updated objects (now compatible to Max 7.2.4):

29 of which were outdated to Max 4, now updated to Max 7:

> - [bitand~] 
- [bitor~] 
- [bitnot~]
- [bitshift~]
- [coll]
- [change~]
- [counter]
- [deltaclip~]
- [log~]:
- [spike~]: 
- [overdrive~]
- [mtr]
- [sustain]
- [funnel] 
- [fromsymbol]
- [uzi]
- [curve~]
- [scope~]
- [count~]
- [tosymbol]
- [snapshot~]
- [decode]
- [cartopol]
- [poltocar]
- [trough]*
- [peak]* 
* fixed the argument: initially thought as a bug, but seems that indeed there were no arguments in Max 4! So this is an update...
- [atanh~]: **
- [asin~]: **
- [acos~]: **
- [acosh~]: **
 * * earlier code said it checked there was no protection against 'nan'/'inf' - now I've checked and there is, I can't check versions earlier than 5 of max so I'm gonna consider this was really checked before: thus this is an update and not a bug - but there's a good chance it just might have been an actual bug.

11 outdated to Max 5, now updated to Max 7:
> - [+=~]
- [trapezoid~]
- [triangle~]
- [pong~]
- [buffir~]
- [record~]
- [cycle~]
- [matrix~] 
- [minmax~]
- [bitxor~]
- [wave~]

2 outdated to Max 7 (new functionality introduced in 7.2)

- [midiparse]
- [midiformat]

--------------------

FIXES:

Assorted Fixes (43 Objects affected), including:

> 22 objects that were also updated:
- [bitand~] - fixed for 64 bits & fixing the secondary inlet behaviour
- [bitor~] - fixed for 64 bit & fixing the secondary inlet behaviour
- [bitxor~] - fixed for 64 bit & fixing the secondary inlet behaviour
- [bitnot~] - fixed for 64 bits
- [bitshift~] - fixed for 64 bits
- [coll] - input order, renumber2 method missing (still has known bugs remaining to be fixed)
- [counter] - fixed starting value / 4th inlet bang behaviour / setmin message (still has known bugs remaining to be fixed)
- [mtr] - input for anythings
- [sustain] - input methods, order of flushing noteoffs
- [funnel] - fixed the bang method
- [uzi]: - fixed the ever missing 2nd argument & default arg
- [curve~] - fixed factor (argument/3rd inlet) & max truplets
- [scope~] - several bug fixes (ike many default values; subpatch freeze bug; x/y mode: crash/freeze in 64bits and lines instead of points - aded y mode only, added drawstyle, added properties windows!
- [count~] - fixed the min message, set message and 2nd inlet 
- [+=~] - fixed the float input bug / outputs 0 when signal not connected
- [pong~] - wrapping bug fix 
- [buffir~] - fixed weird behaviour on 64 bits
- [record~] - fixed the output, the reset/append messages and number of channels
- [cycle~] - fixed the DSP reset, made the cosine table symmetric & some bugs with wrapping through the table
- [matrix~] - fixed list input bug (was updating gain arg) 
- [minmax~] - fixed the way it is reset and no signal input behaviour
- [wave~] - fixed number of channels

> 21 objects that were up to date
- [!/] - div by 0 is now 0
- [funbuff] - find method
- [cartopol~] - fixed the behaviour for no input for 1st inlet
- [poltocar~] - fixed the behaviour for no input for 1st inlet
- [anal] - Max size to 16384
- [kink~] - fixed restrains for argument and signal input on 2nd inlet (?)
- [rand~] - neg input becomes 0, workaround to allow max freq input = sample rate;
- [click~] - max setable size to 256
- [cyclone/line~] - max pair to 128
- [train~] - now when width is "0" it has a pulse of 1 sample, and a pulse of "n-1" samples for width == 1 - also fixed the way phase onset actually works.
- [allpass~] - default max delay to 10ms - fixed output for delay = 0 and coef = 0 (was giving total silence) -allow blow ups
- [comb~] - default max delay to 10ms / allowing blowups / ff input for delay = 0
- [lookup~] - max table size is array's size
- [onepole~] - default args
- [play~]  - fixed number of channels
- [append] - fixed useless inlet bug
- [slide~] - added missing reset/slide_up/slide_down message methods, fixed reaching target outputs. 
- [sampstoms~] - float input now reflects on signal output
- [mstosamps~] - float input now reflects on signal output
- [asin] - removed protection against nan (was unchecked)
- [acos] - removed protection against nan (was unchecked)

- Name changes to lowcase and avoiding nameclash  [19 Objects affected]: 
> line~ / scope~ / uzi / borax / bucket / decode / histo / peak / trough / clip / abs~ / log~ / pow~ / clip~ / snapshot~ / table / mousestate / togedge / append

- Fixing proper input types for signal objects [59 objects affected]: 
> ==~ / !=~ / <~ / <=~ / >~ / >=~ / !-~ / !/~ / %~ / +=~ / abs~ / acos~ / acosh~ / allpass~ / asin~ / asinh~ / atan~ / atanh~ / avg~ / bitand~ / bitor~ / bitxor~ / buffir~ / capture~ / cartopol~ / clip~ / comb~ / cosh~ / cosx~ / delay~ / delta~ / deltaclip~ / edge~ / frameaccum~ / framedelta~ / index~ / kink~ / log~ / lookup~ / lores~ / minmax~ / onepole~ / peakamp~ / phasewrap~ / pink~ / poltocar~ / pow~ / rampsmooth~ / reson~ / sinh~ / sinx~ / slide~ / spike~ / svf~ / tanh~ / tanx~ / vectral~ / wave~ / zerox~

--------------------

> In progress:

- Rewriting the whole documentation

- finish fixing [counter]

- finish filtercoeff~
- finish cascade~
- fix degrade args

- test and compare efficiency difference between new alphanumeric objects and cyclone libs.

- Fixing record~ reset stops recording || if loop is on and recording is on, recording should restart even if it had stopped |  table names
- fix line~ and curve~

- "smooth" for biquad~  (biquad~ to 64 bits ?) - denormals / bigsmall (check others too)
- update other filters to 64 bits internal calculations
- train~ to double precision phase
- hilbert~ to 6th order and cycle's sinusoid - fix hilbert~ (cyclone/hilbert~)
- Remaining outdated objects

- make teeth~ as an external
- make rect~ / tri~ and saw~ as externals