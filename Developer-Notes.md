# Pointers

Since pointers aren't overtly specified in the source code, so there is a possibility to assign a var by reference (a shallow copy) rather than a deep copy. So to fix this just use an iterative copy when taking in the data from an event and assigning it to a var. This was found to be the issue with the team-settings color bug.
