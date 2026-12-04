Things already done for the next release (0.9-6 or something):

CHANGELOG:
- Deprecated >~, >=~, <~, <=~, ==~ and !=~ objects, because these were added to Vanilla in version 0.57.
- Improved/fixed zooming in scope~ and comment so they work with the new zooming features of Pd 0.57 and also made them conform to Pd's colors.
- Updated pink~ from ELSE with MC support
- Various crash fixes, compilation fixes and warning from plugdata's version by Tim

not yet:

- [cyclone] now also reports if you are in Pd-L2ork
- [mtr] fixed a crash with 'loop', fixed "trackspeed", added 'length' and "trackspeed" attributes, "definelengthandstop", "playat" and "playatms" messages. Improved help file considerably.