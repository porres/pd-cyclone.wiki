Things already done for the next release (0.9-4 or something):

CHANGELOG:
- Improve github actions and add raspberry pi binaries
- Fixed CMake build for compiling a single binary
- [scope~] improved resizing handle mechanism
- [comment] fixed "mouse release bug" annoying error and initialization with a zoomed patch
- text window improvements: made it whit background (thinking of later adapting to pd's theme). Allow ctrl+s and ctrl+w.
- [coll] fix setting it dirty.
- Improved [cross~], it is now a 4th order filter (even though Max claims theirs is a 3rd order filter). The last one didn't sound good when adding the lowpass and highpass output.