Things already done for the next release (0.9-4 or something):

CHANGELOG:
- Improve github actions and add raspberry pi binaries
- Fixed CMake build for compiling a single binary
- Improved [cross~], it is now a 4th order filter (even though Max claims theirs is a 3rd order filter). The last one didn't sound good when adding the lowpass and highpass output.
- [scope~] improved resizing handle mechanism
- [comment] fixed "mouse release bug" annoying error and initialization with a zoomed patch.
- [prob] removed the functionlity for viewing the data because the MAX original doesno't have it and it makes no sense, cause we can't edit it and save it and you can already see the data with "dump" (which prints on the terminal window). When embedding, now we also have a dirty flag when setting data, just like [cyclone/coll] and [cyclone/table] (even though the MAX original doesn't do it)/
- Text Editing Window Improvements: made it whit background (thinking of later adapting to pd's theme). Allow ctrl+s and ctrl+w. This affects [cyclone/seq], [cyclone/coll], [cyclone/table], and [cyclone]/[capture~] (again, [cyclone/prob] doesn't have it anymore). Also make manually editing the window and saving it set the dirty flag on the patch for [coll]/[table] (and not only changes via messages as before). 
- [coll]/[table] improved dirty management as it wouldn't mark dirty if the owning canvas wasn't visible (which was a stupid hack to not mark it as dirty when loading the patch). 
- [table] fixed trying to open the name argument as if it was a file. Now resizing updates the editing window if it is opened.
- Fixed many typos in the docs.