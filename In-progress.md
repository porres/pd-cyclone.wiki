Things already done for the next release (0.7-1):

CHANGELOG:

- Opening "all_objects" doesn't crash Pd anymore and we don't know why it did.
- Fixed [play~] bang output to just bang once when stopping.
- [cyclone]: added 2nd and 3rd outlet for pd version and flavor
- [comment]: fix setting receive name from properties, improved loading internal symbols and made it deprecated and removed from the other help files... (this will stick around but will receive no further real attention other than a real crucial bug and will be kept for backwards compatibility - just consider using [note] from ELSE instead, because it's the actual original object now and the one I'll keep working on)
