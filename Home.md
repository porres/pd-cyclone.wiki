Welcome to the pd-cyclone wiki!

cool info will be added here


#changelog:

1 Bug Fix:
- [train~]: now it gives us a click when width == 0 as it should.

6 Updated (now compatible to Max 7) and also eventually fixed objects:
- [pong~]: (considered related to Max 5), plus some bug fixes. 
- [scope~]: (considered related to Max 4) plus some bug fixes (but has some known bugs yet to be fixed). 
- [bitxor~]: (considered related to Max 5)
- [curve~]: (considered related to Max 4) 
- [deltaclip~]: (considered related to Max 4)
- [trapezoid~]: (considered related to Max 5)

18 New objects (compatible to Max 7)
- [atodb]/[atodb~]/[dbtoa]/[dbtoa~] 
- [loadmess]
- [pong]: (introduced in Max 6)
- [round]/[round~]
- [trunc~]
- [equals~]: (alphanumerical version of the nettles object [==~]) 
- [greaterthan~]: (alphanumerical version of the nettles object [>~])
- [greaterthaneq~]: (alphanumerical version of the nettles object [>=~])
- [lessthan~]: (alphanumerical version of the nettles object [<~])
- [lessthaneq~]: (alphanumerical version of the nettles object [<=~])
- [modulo~]: (alphanumerical version of the nettles object [%~])
- [notequals~]: (alphanumerical version of the nettles object [!=~]) 
- [rdiv~]: (alphanumerical version of the nettles object [!/~])
- [rminus~]: (alphanumerical version of the nettles object [!-~])

12 new Nettles abstractions:
Abstractions to be loaded instead of the 12 nettles objects if the library is not declared - also included help files for each of them a new help files for the nettles library too. The abstractions just loads the object with the library declared. 

In the To Do list: - load these objects without the need to declare. 

3 new abstractions (to hopefully become compiled objects soon):
- [thresh~]
- [downsamp~]
- [degrade~]

New redesigned [output~] abstraction


==========================================

In progress: new [scale] object;

To do;
- sixth inlet cannot receive values, it gives error in console => scale: no method for 'setexpo'
- bang method: When you bang, it needs to output the scaling function on the last received float input... this works. Now, if the cold inlets receive new values, the scaling function is performed on the last received input with the new scaling parameters (this doesn't work yet);
- implement a [max 0] function for exponential argument in non classic mode and [max 1] for classic mode - I tried negative values in modern mode and it didn't work - the object kept working as if the exponential wasn't 0 - actually it doesn't even load a 0 as exponential;
- remove "classic method" - it doesn't exist in max, is only set via attribute @classic 0 or 1 (so we need to include this attribute instead of the message) - default is "1" by the way - the pd object is set to "modern" (classic 0) by default.