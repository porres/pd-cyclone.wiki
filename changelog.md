#Cyclone 0.3-beta-1 changelog:

**About the update:**

- Besides bug fixing, in this unreleased update that we are still currently working on, the main focus is on creating new objects and updating outdated objects. Updating objects means including new functionalities present in the current version of Max (Max 7).

- We are also completely rewriting the documentation and scrutinously hunting bugs.


                   ** Find below some things that have already changed **

--------------------

> Changed version from 0.2beta1 to 0.3-beta-1

--------------------

> Name changes to lowcase and nameclash avoiding (19 Objects affected): 
- line~ | scope~ | uzi | borax | bucket | decode | histo | peak | trough | clip | abs~ | log~ | pow~ | clip~ | snapshot~ | table | mousestate | togedge | append

--------------------

> Fixes (13 Objects afected): 
- [bitnot~] now float input sets mode
- [bitshift~] now float input sets mode
- [click~] max setable size to 256
- [cyclone/line~] max pair to 128
- [train~] now when width is "0" it has a pulse of 1 sample, and a pulse of "n-1" samples for width == 1 - also fixed the way phase onset actually works.
- [allpass~] default max delay to 10ms - fixed output for delay = 0 and coef = 0 (was giving total silence)
- [comb~] default max delay to 10ms 
- [lookup~]  - max table size is array's size
- [play~]  - restricting to 1, 2 or 4 channels out
- [spike~]  - added missing bang method
- [slide~] - added missing reset/slide_up/slide_down message methods, fixed reaching target outputs. 
- [sampstoms~] - float input now reflects on signal output
- [mstosamps~] - float input now reflects on signal output

--------------------

> 17 Updated objects (now compatible to Max 7) and also eventually fixed:

=> Complete updates:
- [snapshot~]: (related to Max 4)
- [deltaclip~]: (related to Max 4)
- [count~]: (related to Max 4) - still needs more fixes  
- [uzi]: (related to Max 4) + fixing the long time ever missing 2nd argument
- [scope~]: (related to Max 4) + some bug fixes (default values/crash in 64bits) - still needs more fixes
- [curve~]: (related to Max 4) + fixed factor (argument/3rd inlet) and max tuplets to 42 & added stop/pause/resume
- [pong~]: (related to Max 5) + some bug fixes
- [buffir~]: (related to Max 5) + fixed weird behaviour on 64 bits
- [record~]: (related to Max 5) Added attributes + bug fixes: output/reset/append/restricted to 1/2/4 channels
- [cycle~]: (related to Max 5) - reset on DSP, new symmetric table 16k 64bits, added setall / buffer / buffer_offset / buff_sizeinsamps / messages/attributes from Max6 - fixed some bugs with wrapping through the table.
- [matrix~]: (related to Max 5) + some fixes (list was updating gain arg)
- [minmax~]: (related to Max 5) - still needs more fixes
- [+=~]: (related to Max 5)  
- [bitxor~]: (related to Max 5) - still needs more fixes
- [trapezoid~]: (related to Max 5)
- [triangle~]: (related to Max 5)

=> Partial Update:
- [delay~]: (related to Max 4) added maxsize message from Max 5

--------------------

> 17 New objects + help files (compatible to Max 7)
- [downsamp~]
- [biquad~]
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
- [scale~]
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

> 1 new abstraction (to hopefully be coded soon):
- [degrade~]

--------------------

> New redesigned [output~] abstraction

--------------------

> In progress:

- "smooth" for biquad~ 
- biquad~ to 64 bits

- add inconsistencies in help files for method messages corresponding to attributes when they can only be set via "attrui" (scale, round, round~, pong, pong~, scope~, matrix~) 

Fixing updated objects:
- Fixing scope~ (introduced issue of GUI freezing in XY mode)
- Fixing record~ (table names)
- Fixing cycle~ fix buffer attribute/message attribute
- Fixing count~ Second inlet value is retrigerring counter, work out some messages like stop and audio signal

> To Do:

- train~ to double precision phase

- update other filters to 64 bits internal calculations

- Remaining 4 incompatible to MSP 7 objects: delay~ / play~ / average~ / wave~ / 

- make gate~ and select~ objects
- make a pak object

- fix signal objects' inlets data types, avoid float input. At updated and new (nettles - old too) ones.

- filtercoef~ abstraction

- make teeth~ as an external