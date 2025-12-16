Fuzzing Notes – dataproc-agent

Why I Used Fuzzing
The dataproc-agent reads binary files from outside, so I wanted to see how it behaves with unexpected inputs.
While checking the code, I noticed:
Binary file parsing
Record sizes coming from input
Memory allocation based on file values
A special FAST_MODE that changes behavior
Because of this, fuzzing made sense.
How I Built and Tested
I compiled the program normally and also with AddressSanitizer to catch memory bugs.

Normal build:
gcc -g -O0 -Wall -Iinclude src/*.c -o dataproc-agent

ASan build:
gcc -g -O0 -Wall -Iinclude -fsanitize=address -fno-omit-frame-pointer src/*.c -o dataproc-agent-asan

I used small binary files (generated with a script) to test different cases.
FAST_MODE Crash Found (Main Fuzzing Result)
The most serious issue appeared only when FAST_MODE was enabled.

Command used:
DATAPROC_FAST=1 ./dataproc-agent-asan crash_fast_mode_oob.bin

What happened:
Program started normally
Crashed inside process_record
AddressSanitizer reported a heap-buffer-overflow
ASan error (important part):

ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 5
#1 process_record src/memory.c:28

What this means:
Code reads 1 byte past the payload buffer
Bug only appears in FAST_MODE
Without ASan, the program usually does not crash
Why This Bug Is Hard to Find
FAST_MODE is not enabled by default
Bug is only a 1-byte over-read
Program often keeps running normally
Manual testing would miss it
Fuzzing with ASan makes this visible.
Other Issues Found While Testing
Large Record Count (Design Issue)

Test: record_count = 65535

[SEC]record_count:65535
[WARN]INSTR:DESIGN_VIOLATION:record_count_exceeds_MAX_RECORDS

The program trusts the input and processes all records.

Truncated File (Telemetry Issue)

Test: Header says 10 records, file has only 3

[WARN]INSTR:TELEMETRY_GAP:fread_type_failed
[SEC]INSTR:partial_parse:records_completed:3

Parsing stopped early without a clear error.

Memory Leak

Test: 4 records

[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:1
[SEC]INSTR:memory:leaked_at_index:3

Odd-indexed records were never freed.

Silent Failure (Oversized Length)
Test: record length = 65535

[WARN]INSTR:SILENT_FAILURE:oversized_length_accepted
[STATS] records_processed=1 invalid_records=0

Record was accepted as valid without error.