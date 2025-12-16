Fuzzing Crash Evidence (ASan)
Test Setup
System: Ubuntu (WSL)
Compiler: GCC
Build: AddressSanitizer enabled
Mode: DATAPROC_FAST=1
Crash Input Used
File: crash_fast_mode_oob.bin
This input contains:
1 record
record length = 4 bytes
payload = "AAAA"
The input looks valid and works in normal mode.

How I Triggered the Crash
DATAPROC_FAST=1 ./dataproc-agent-asan crash_fast_mode_oob.bin

Actual ASan Output (Important Part)
ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 5
#1 process_record src/memory.c:28
#2 main src/main.c:47


ASan reports that the program read 5 bytes from a buffer that only has 4 bytes.
What Went Wrong
In FAST_MODE, the code does this:
memcpy(dest, rec->data, rec->len + 1);

But:
rec->data is only rec->len bytes long
Copying len + 1 reads one byte past the buffer
This causes a heap-buffer-overflow.
Why This Bug Is Hard to Notice
FAST_MODE is not enabled by default
The bug is only 1 byte
Program usually does not crash without ASan
Normal testing would not detect it
Only AddressSanitizer clearly shows the problem.

Result
Crash confirmed with ASan
Exact location identified (process_record, memory.c)
Bug does not crash in normal execution
Requires FAST_MODE + sanitizer
This confirms a fuzzer-only memory bug that would be missed by regular testing.