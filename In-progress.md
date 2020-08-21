What we already did for the next release (0-5.3):

- [cyclone]: Pd version check fixed in the cyclone binary (previous version would complain if you installed a version higher than 0.51-0).

- [togedge]: fix not allowing non integer floats

- [mousestate]: 
   - Fixed poll message (regression bugs from 0.5-0 and 0.3). 
   - Fixed bugs in reset/zero message (update values only or if polling) 
   - Fixed polling for multiple objects in different modes.

- [scope~]: added a missing receive symbol box in the properties window.

- [comment]:
   - fixed getting the object's area, fix properties window for 'bg flag', better handling of "\" in append/prepend methods.
   - now we draw an outline when in edit mode. 
   - there's a better handling of resizing now as well.
   - Added support for foreign alphabets.
   - More examples in the documentation on how to use backslash and different alphabets.
   - Properties: better handling of 'empty' receive symbols; added dropdown buttons for text justification and font face.
