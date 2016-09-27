- [bitsafe~]: (was in Max 5, though not documented)
- [pong]: (introduced in Max 6)

--------------------

45 Updated Objects, including:

- 1 Partially Updated:
> [delay~] - (related to Max 4) added maxsize message from Max 5

- 40 Updated objects (now compatible to Max 7.2.4):

30 of which were outdated to Max 4, now updated to Max 7:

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
- [offer]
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