Things already done for the next release (0.9-6 or something):

CHANGELOG:
- Deprecated >~, >=~, <~, <=~, ==~ and !=~ objects, because these were added to Vanilla in version 0.57.
- Improved/fixed zooming in scope~ and comment so they work with the new zooming features of Pd 0.57 and also made them conform to Pd's colors.
- [mtr] fixed a crash with 'loop'. Actually included "trackspeed" for all tracks as a message in the left inlet (oops). Improves "trackspeed" and "speed" handling, making it behave flawlessly (unlike MAX by the way). Added 'length' attribute. Added "definelengthandstop", "playat" and "playatms" messages. Improved help file considerably! This is still not fully compliant to 7.3.5, there's still more to do, but full compatibility won't be possible anyway... as I have noted before...
- Updated [pink~] from ELSE with MC support
- Various crash fixes, compilation fixes and warning from plugdata's version by Tim
- [cyclone] now also reports if you are in Pd-L2ork
