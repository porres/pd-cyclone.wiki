Things already done for the next release (0.9-5 or something):

CHANGELOG:
- Improved how to save the preferences menu to enable/disable the browser plugin! Now it automatically saves the setting within Pd's gui preferences mechanism (instead of a file) so it persists even when updating Pd or Cyclone from now on. The menu entry is also simply a checkbox now.
- [buffer~], fixed arg loading when not having a filename.
- [seq] fixed improper timing issues when driven by external clock.
- fixed setting seed for [drunk] and documented 'seed 0'.
- [comment]/[scope~] now uses Pd's color for select color, outline and inlets
- better handling of 0/1-length lists (which must be treated as bang/symbol/float). Affects the following objects: seq, atodb, buddy, count, cycle, dbtoa, funnel, fromsymbol, iter, join, maximum, minimum, mean, mtr, pv, scale, matrix~, prob, record~, sprintf, substitute, spray, switch, thresh, tosymbol and zl.
