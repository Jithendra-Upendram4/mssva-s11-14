System Overview – dataproc-agent

What This Program Does
dataproc-agent is a program that reads data from a binary file and processes it record by record.
The input format is custom, and the program assumes the input is mostly correct.
There was no proper security review done earlier, so many assumptions are left unchecked.
High-Level Structure
The program is split into multiple C files, each handling one part of the work.

main.c
 ├─ config.c
 ├─ parser.c
 ├─ record.c
 ├─ validate.c
 ├─ memory.c
 ├─ stats.c
 └─ telemetry.c

Each file handles a specific task, but they depend heavily on each other.
How Data Flows Through the Program
Input File
Program reads a binary file given as input.
Header Parsing (parser.c)

Reads:
version
record_count
flags
Assumes reads always succeed.
Record Parsing (record.c)
Allocates memory for record_count records.
Reads each record from the file.

Validation (validate.c)
Checks basic things like NULL values and zero length.
Does not check if values are too large.

Processing (memory.c)
Copies and processes record payload.
Has a special FAST_MODE path.

Statistics (stats.c)
Counts processed and invalid records.

Telemetry (telemetry.c)
Prints logs and warnings (not for all failures).

Binary File Format (What the Program Expects)
Header Format
Offset  Size  Meaning
0       1     version
1       2     record_count (little-endian)
3       1     flags

Record Format
Offset  Size     Meaning
0       1        record type
1       2        record length
3       length   payload data

All sizes and counts come directly from the file, not from trusted code.