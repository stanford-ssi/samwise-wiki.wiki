Documentation coming soon!

- issue tracking documentation (ui, tags, etc)

# Part Number Documentation

<img width="731" height="224" alt="partno(2)" src="https://github.com/user-attachments/assets/989fc555-b109-40cc-be9a-8680e062c326" />

_The general part number structure._

Each subassembly has a two-digit code, from 00 to 99. Each part number begins with its subassembly code, then a four-digit code that describes what part type it is.

**A couple examples:**

*Part numbers are still being determined and implemented, so any specific codes are subject to change!*

-00 is the subassembly prefix for Z+, 01 is the prefix for Pycubed. 0024 is the code for "tray." So the Z+ tray is 00-0024, the Pycubed tray is 01-0024, etc.

-Harnesses, collectively, are treated as their own subassembly with code 99. So every harness follows the form 99-xxxxvy.z

To track revisions, the revision number (y.z) is placed after a "v" at the end of the part number (e.g. 00-0024v3.2 for rev 3.2 of the Z+ tray).

A dictionary of subassembly and part codes will be added at some point trust.