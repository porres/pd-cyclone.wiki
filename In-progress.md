What we already did for the next release (0.5-6 or something):

- [split] is now float mode only
- added safeguards for [deltaclip~] so it doesn't go crazy
- [grab] can now also grab from built-in receive names in GUIs
- Fixed a bug in [zl queue] (not clearing and sending '-1' after reaching a size of 0).
- Fixed objects aliases without capital letters in linux (scope~, bucket, clip~, peak, table, trough).
- Some minor documentation fixes and improvements.