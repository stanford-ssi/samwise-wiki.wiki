Documentation coming soon!

- issue tracking documentation (ui, tags, etc)

# Part Number Documentation

## This is very preliminary, feel free to edit! All numbers linked to subassemblies or parts are hypothetical and stc

**Open questions:**

-How many digits do we need for each of these codes?

-What method will we use to determine codes for each subassembly/part?

-[probably some other things]

<img width="585" height="223" alt="partno(1)" src="https://github.com/user-attachments/assets/6e6c2f99-d456-430d-94de-0ca084717c6c" />

_The general part number structure._

Each subassembly has a two-digit code, ranging from 00 (tbd) to xx (tbd). (Or use letters? e.g. PY for pycubed) Each part number begins with its subassembly code, then a three-digit code **(does av need more than 3 digits?)** that describes what part type it is.

**A couple examples:**

-00 is the subassembly prefix for Z+, 01 is the prefix for Pycubed. 024 is the code for "tray." So the Z+ tray is 00-024, the Pycubed tray is 01-024, etc.

-Harnesses have the prefix for both of their parent subassemblies. The generic harness code is 500, and specific harnesses count up from 500. So the cables from Z+ to Pycubed would be 00-01-500 and 00-01-501.

To track revisions, the revision number is placed after a slash at the end of the part number (e.g. 00-024/3 for rev 3 of the Z+ tray).

A dictionary of subassembly and part codes will be added at some point trust.