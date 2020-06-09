What we already did for the next release:

- Re-added support for capital letters aliases - this is for backwards compatibility and now the object prints and error telling the user to change to the new name. The affected objects are: cyclone/append (\*); bucket; cyclone/clip (\*); decode; histo; mousestate; peak; cyclone/table (\*); togedge; trough; uzi; cyclone/clip~ (\*); cyclone/line~ (\*); scope~; cyclone/snapshot~ (\*)

(*) these classes need the 'cyclone/' prefix to avoid name clashes with vanilla internals - see help file for more information.


- Fixed some type formats for [sprintf] and updated the documentation.
- Fixed a bug with [zl delace] in windows where the 2nd outlet wasn't working
- Fixed a bug in [active] where right click would deactivate in linux
- Added a few new message methods/attributes to [number~], thanks to the new inlet~ 'fwd' feature from Pd 0.51 (namely bang, list, set, ft1, interval, minimum, maximum, bgcolor, textcolor).
- [scope~]: 
   - Added zoom support and now the patch properly asks if you want to save changes when parameters change. 
   - Fixed a regression bug in scope~ where it wouldn't draw if loaded in a patch with DSP on
- [comment]:
   - Added zoom support and now the patch properly asks if you want to save changes when parameters change. 
   - Visual change where it now shows its inlet while in edit mode (like it happens in Max)
   - Fixed a bug in [comment] where it couldn't load font names that had spaces (such as "DejaVu Sans Mono") and made the default font "DejaVu Sans Mono" like in Pd. But this only works well in Pd 0.51-0 or later!
   - Documentation has been revised to only contain DejaVu Sans Mono fonts in all cyclone/comment objects
   - Updated [comment] to add missing Max 5 parameters (added 'fontface', 'underline' and 'bgcolor' methods/attributes, plus an extra 'bg' method/attribute to suppress background)
   - Also added 'textjustification' from Max6. This object isn't fully compliant to Max6+ and is the only one that will not be fully updated - for instance, it misses all that "bubble stuff". Nonetheless, this was the last object that needed further updates from cyclone's 0.3's goal to update objects to Max 7. This means that this mission is finally completed!

- Re-added support for capital letters aliases - this is for backwards compatibility and now the object prints and error telling the user to change to the new name. The affected objects are: cyclone/append (\*); bucket; cyclone/clip (\*); decode; histo; mousestate; peak; cyclone/table (\*); togedge; trough; uzi; cyclone/clip~ (\*); cyclone/line~ (\*); scope~; cyclone/snapshot~ (\*).

(*) these classes need the 'cyclone/' prefix to avoid name clashes with vanilla internals - see help file for more information.