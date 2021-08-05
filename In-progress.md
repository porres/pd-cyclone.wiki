What we already did for the next release (0.5-6):

- [split]: now it's float mode only
- [deltaclip~]: added safeguards so it doesn't go crazy
- [grab]: now it can also grab from built-in receive names in GUIs
- [zl queue]: fixed a bug (not clearing and sending '-1' after reaching a size of 0).
- [borax]: added error when creating as Borax.
- Fixed the code for issues with capital letters aliases (yikes, we must have gotten things right now), and also fixed packaging the aliases in linux (yikes again, but no code has changed here).
- Some minor documentation fixes and improvements.