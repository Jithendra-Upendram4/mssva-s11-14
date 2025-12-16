Fuzzing Evidence

I used fuzzing to see how dataproc-agent behaves when it gets unexpected or broken input files. I was not trying to exploit anything, only to understand how the program breaks when its assumptions are wrong.

Test Setup

System: Ubuntu (WSL)
Compiler: GCC
Build: AddressSanitizer enabled
Mode Tested: Normal mode and DATAPROC_FAST=1
FAST_MODE Crash Found

While testing, I noticed that crashes only happen when FAST_MODE is enabled.
The same input works fine in normal mode.

Command used:
DATAPROC_FAST=1 ./dataproc-agent-asan crash_fast_mode_oob.bin


What happened:
The program started normally
While processing the first record, it crashed
AddressSanitizer reported a heap-buffer-overflow
ASan error (important part):

ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 5
#1 process_record memory.c:28
#2 main main.c:47


What this means:
The program reads past the allocated buffer
This is an off-by-one memory bug
It only shows up in FAST_MODE
Without ASan, the bug is hidden
Other Inputs Tested
Large Record Count
I tested a file with a very large record count (65535).

Result:
Program accepts the value
Tries to process all records
Only a warning appears when instrumentation is enabled
This shows the program trusts input too much.

Truncated File
I tested a file where the header says 10 records, but only 3 are present.

Result:
Parsing stops early
Program continues normally
No clear error without extra logs
This is a silent failure.
Memory Leak Pattern
I tested a file with 4 records.

Result:
Memory is freed for some records
Memory is not freed for others
Program finishes without crashing
This confirms a memory leak that does not stop execution.
Oversized Record Length
I tested a record with a very large length value.

Result:
Record passes validation
Program continues normally
Only instrumentation shows something is wrong
This is another silent failure.
Why Fuzzing Was Needed
These problems are hard to find because:
FAST_MODE is not enabled by default
Some bugs are only 1 byte
Program often keeps running
No crash without sanitizers
Normal testing would miss them