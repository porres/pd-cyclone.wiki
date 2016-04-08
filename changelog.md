#Cyclone 0.3-beta-1 changelog:

> About the update

- In this unreleased update that we are still currently working on, the main focus is on creating new objects and updating outdated objects. Updating objects means including new functionalities present in the current version of Max (currently Max 7). So new and updated objects are according to Max 7.

- We are also completely rewriting the documentation and scrutinously hunting bugs.


--------------------
> **Find below a list of things that have already changed:**

--------------------

> Changed version from 0.2beta1 to 0.3-beta-1

--------------------

> 8 Updated (now compatible to Max 7) and also eventually fixed MSP objects:
- [pong~]: (considered related to Max 5), plus some bug fixes. 
- [scope~]: (considered related to Max 4) plus some bug fixes (but has some known bugs yet to be fixed). 
- [bitxor~]: (considered related to Max 5)
- [curve~]: (considered related to Max 4) 
- [deltaclip~]: (considered related to Max 4)
- [trapezoid~]: (considered related to Max 5)
- [triangle~]: (considered related to Max 5)
- [+=~]: (related to Max 5)

> 1 Updated (now compatible to Max 7) and also eventually fixed MAX objects:
- [uzi]: (related to Max 4), plus fixing the long time ever missing second argument.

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

> Restoring original cyclone library including only the subset of non-alphanumeric objects
- These are: [!-], [!/], [==~], [!=~], [<~], [<=~], [>~], [>=~], [!-~], [!/~], [%~], [+=~]

--------------------

> 12 New individual objects in cyclone with alphanumeric versions of the non alphanumeric objects loaded as a library (compatible to Max 7)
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

==========================================

> In progress:

- Fixing scope~
- Fixing curve~
- updating matrix~
- fixing and updating buffir~ (doesn't work in 64 bits)

- Make [scale~] object using the code of scale as a basis: (Remove methods for main (left) inlet: remove methods for bang, list and float. Main inlet is only for signal input, others can accept signal and float (which is internally converted to signal).

Name change and name clashing:
- avoid name clashes with vanilla (abs~ / clip~ / log~ / pow~ / snapshot~) and others
- Change 1st Capital of not needed objects (Uzi/Scope~)
    DONE: cyclone/line~ | scope~ | uzi

> To Do or think about:

Bug Fixes:
- [train~]: should click when width == 0.
- [sampstoms~] & [mstosamps~]: float input should reflect on signal output.

Other:
- force or suggest and warn about installing cyclone in the pd application folder

