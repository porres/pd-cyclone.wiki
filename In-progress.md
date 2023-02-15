Things already done for the next release (0.7-0):

CHANGELOG:

- [number~] can now print 'nan' thanks to new features in Pd P.53

- [comment]: We finally have a decent properties window (thanks to Tim Schoen)!!! Fixed some issues with zooming. Fixed many issues with resizing and also justification. Fixed saving parameters. Improved drawing the handle. Fixed resizing when maximum width wasn't set. Added undo. Added outline parameter. Added width parameter (this was only set before via dragging the handle in edit mode). This is now diverging from the original MAX object and is becoming more of a clone of [else/note], an object from the ELSE library.
- [scope~]: Fixed resizing issues when zoomed. Added undo. Minor cosmetic changes that were considered unnecessary as it only tried to mimmick a bot more the original aspect in MAX when selecting the object and we're already failing in doing that so 100% perfectly anyway and other minor cosmetic improvements.

- [pink~] is now a whole new object stolen from ELSE, which has more features but it's also backwards compatible.
- [pow~] added missing 'Pow~' alias for Linux and error/warning (like other objects that clash in Vanilla)
- [coll] now updates window if it's opened and when you use the 'read'/'readagain' messages
- [acosh] fixed bug calculating the value
- [record~] fixed regression bug loading arguments
- [out~] object, borrowed from ELSE, removed and not used in the documentation anymore, we now use [output~] which should be called from Pd's 'extra' library (it was included there in version 0.52).
- [mtr] starting to update this object to MAX 7 at last. Added attributes @speed / @trackspeed and @loop. 