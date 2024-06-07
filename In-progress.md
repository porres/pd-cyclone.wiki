Things already done for the next release (0.9-0 or something):

CHANGELOG:

- Compilation and binaries in double precision is now supported and provided
- [buffer~]: Added support for 64-bit audio files in [buffer~] (Pd 0.55 in double precision is required for this); now it finds files relative to the patch (thanks to [file which]'s new feature in Pd 0.55).
- fixed a bug in [zl.group] where it did not load the default arg
- fixed regression bugs in [offer], list input works now and other things that were funny seems ok now (we introduced this bug in 0.3)