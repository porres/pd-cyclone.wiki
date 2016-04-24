#Cyclone 0.3-beta-1 changelog:

**About the update:**

- Besides bug fixing, in this unreleased update that we are still currently working on, the main focus is on creating new objects and updating outdated objects. Updating objects means including new functionalities present in the current version of Max (Max 7).

- We are also completely rewriting the documentation and scrutinously hunting bugs.


                   ** Find below some things that have already changed **

--------------------

> Changed version from 0.2beta1 to 0.3-beta-1

--------------------

> Name changes to lowcase and nameclash avoiding. 19 Objects affected: 
- line~ | scope~ | uzi | borax | bucket | decode | histo | peak | trough | clip | abs~ | log~ | pow~ | clip~ | snapshot~ | table | mousestate | togedge | append

--------------------

> Fixes (6 Objects afected): 
- [train~] now when width is "0" it has a pulse of 1 sample, and a pulse of "n-1" samples for width == 1 - also fixed the way phase onset actually works.
- [allpass~] default max delay to 10ms - fixed output for delay = 0 and coef = 0 (was giving total silence)
- [comb~] default max delay to 10ms 
- [play~]  - restricting to 1, 2 or 4 channels out
- [sampstoms~] - float input now reflects on signal output
- [mstosamps~] - float input now reflects on signal output

--------------------

> 17 Updated objects (now compatible to Max 7) and also eventually fixed:

=> Complete updates:
- [snapshot~]: (related to Max 4)
- [deltaclip~]: (related to Max 4)
- [count~]: (related to Max 4) - still needs more fixes  
- [uzi]: (related to Max 4) + fixing the long time ever missing 2nd argument
- [scope~]: (related to Max 4) + some bug fixes - still needs more fixes
- [curve~]: (related to Max 4) + fixed factor (argument/3rd inlet) & added stop/pause/resume
- [pong~]: (related to Max 5) + some bug fixes
- [buffir~]: (related to Max 5) + fixed weird behaviour on 64 bits
- [record~]: (related to Max 5) Added attributes + fixed sync output; restricted to 1/2/4 channels
- [matrix~]: (related to Max 5) + some fixes
- [minmax~]: (related to Max 5) - still needs more fixes
- [+=~]: (related to Max 5)  
- [bitxor~]: (related to Max 5)
- [trapezoid~]: (related to Max 5)
- [triangle~]: (related to Max 5)

=> Partial Updates:
- [delay~]: (related to Max 4) added maxsize message from Max 5
- [cycle~]: (related to Max 5) - reset on DSP, new symmetric table 16k 64bits, added setall / buffer_offset / buff_sizeinsamps / messages from Max6 (still missing attributes).

--------------------

> 14 New objects + help files (compatible to Max 7)
- [acosh]
- [asinh]
- [atanh]
- [atodb]
- [atodb~]
- [dbtoa] 
- [dbtoa~] 
- [loadmess]
- [round]
- [round~]
- [scale]
- [trunc~]
- [thresh~]
- [pong]: (introduced in Max 6)

--------------------

> cyclone sub-library: - Restoring original cyclone library  but only including the subset of non-alphanumeric objects. These are: 
- [!-], [!/], [==~], [!=~], [<~], [<=~], [>~], [>=~], [!-~], [!/~], [%~], [+=~]

--------------------

> 12 New individual objects in cyclone with alphanumeric versions of the non alphanumeric objects loaded as a library (compatible to Max 7) - and individual help files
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
  
--------------------

> 3 new abstractions (to hopefully become compiled objects soon):
- [biquad~]
- [downsamp~]
- [degrade~]

--------------------

> New redesigned [output~] abstraction

--------------------

> In progress:

FIX EQUALS!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

- add inconsistencies in help files for method messages corresponding to attributes when they can only be set via "attrui" (scale, round, round~, pong, pong~, scope~, matrix~) 

- finish updating cycle~ (include attributes)

Fixing updated objects:
- Fixing matrix~ (list updating gain arg)
- Fixing scope~
- Fixing record~

- finish biquad~ as an external
- making downsamp~ as an external

> To Do:

- train~ to double precision phase

- biquad~ to 64 bits

- update other filters to 64 bits internal calculations

- Remaining incompatible MSP objects: 
play~ / average~ / wave~ / delay (max 6) / cycle~

- Make [scale~] object using the code of scale as a basis: (Remove methods for main (left) inlet: remove methods for bang, list and float. Main inlet is only for signal input, others can accept signal and float (which is internally converted to signal).

- make gate~ and select~ objects
- make a pak object

- fix signal objects' inlets data types, avoid float input. At updated and new (nettles - old too) ones.

- make teeth~ as an external