What we already did for the next release (0.6-1):

- fixed many typos.
- bitwise signal operators now are not "bitsafe"  
- objects can now find and open files added to Pd's search path, affected objects: [funbuff], [mtr], [capture], [capture~], [table], [seq] and [coll].
- [scope~]/[comment]:
  - fixed tcl error when closing a subpatch with a note object in it while in edit mode (reopening the patch would ruin things up).
  - fixed deleting the resizing handle when deleting the object.