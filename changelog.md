#Cyclone 0.3-beta-1 changelog:

> About the update

- In this update we are still working on, the main focus is on creating new objects and updating outdated objects. Updating objects means including new functionalities present in the current version of Max (currently Max 7). So new and updated objects are according to Max 7.

- We are also completely rewriting the documentation and doing an scrutinous bug hunting.


--------------------
> **Find below a list of things that have already changed:**

--------------------

> Changed version from 0.2beta1 to 0.3-beta-1

--------------------

> 7 Updated (now compatible to Max 7) and also eventually fixed objects:
- [pong~]: (considered related to Max 5), plus some bug fixes. 
- [scope~]: (considered related to Max 4) plus some bug fixes (but has some known bugs yet to be fixed). 
- [bitxor~]: (considered related to Max 5)
- [curve~]: (considered related to Max 4) 
- [deltaclip~]: (considered related to Max 4)
- [trapezoid~]: (considered related to Max 5)
- [triangle~]: (considered related to Max 5)

--------------------

> 14 New objects (compatible to Max 7)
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

> 12 New Cyclone objects to replace the old nettles library, plus alphanumerical aliases
- [==~] or [equals~] 
- [>~] or [greaterthan~]
- [>=~] or [greaterthaneq~]
- [<~] or [lessthan~]
- [<=~] or [lessthaneq~]
- [%~] or [modulo~]
- [!=~] or [notequals~] 
- [+=~] or [plusequals~] 
- [!/~] or [rdiv~]
- [!-~] or [rminus~]
- [!/] or [rdiv]
- [!-] or [rminus]

--------------------

> 3 new abstractions (to hopefully become compiled objects soon):
- [biquad~]
- [downsamp~]
- [degrade~]

--------------------

> New redesigned [output~] abstraction

--------------------

> To Do or think about:

> Bug Fixes:
- [train~]: should click when width == 0.
- [sampstoms~] & [mstosamps~]: float input should reflect on signal output.

- "cyclone/" before objects names in help files

==========================================

In progress: make scale~ object using the code of scale as a basis:

- Remove methods for main (left) inlet: remove methods for bang, list and float. Main inlet is only for signal input, others can accept signal and float (which is internally converted to signal.