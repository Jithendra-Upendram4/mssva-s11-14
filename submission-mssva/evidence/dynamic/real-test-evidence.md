Real Dynamic Test Evidence

I ran the dataproc-agent multiple times with different inputs to see how it behaves while running. I used normal builds and AddressSanitizer builds. I also added simple logs ([SEC], [WARN]) only to observe behavior, not to fix bugs.

All tests were done on Ubuntu (WSL) using GCC.

Build Used
Normal build:
gcc -g -O0 -Iinclude src/*.c -o dataproc-agent

ASan build:
gcc -g -O0 -Iinclude -fsanitize=address -fno-omit-frame-pointer src/*.c -o dataproc-agent-asan

Test 1: Normal Input (2 Records)
Command:
./dataproc-agent test_normal_2records.bin


Output (important lines):

[SEC]record_count:2
[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:1


What I saw:
Program runs normally
Memory is freed for record 0
Memory is NOT freed for record 1
Program finishes without error
This shows a memory leak that does not crash the program.

Test 2: Large Record Count (Design Issue)
Input: record_count = 65535
Command:
./dataproc-agent test_large_count.bin


Output (important lines):

[SEC]record_count:65535
[WARN]INSTR:DESIGN_VIOLATION:record_count_exceeds_MAX_RECORDS
[STATS] records_processed=65535 invalid_records=65530


What I saw:
Program trusts the record_count from file
MAX_RECORDS is not enforced
Many invalid records are processed
This breaks a design assumption.

Test 3: Truncated File (Telemetry Issue)
Input: Header says 10 records, only 3 exist
Command:
./dataproc-agent test_truncated.bin


Output (important lines):

[WARN]INSTR:TELEMETRY_GAP:fread_type_failed
[SEC]INSTR:partial_parse:records_completed:3
[STATS] records_processed=3 invalid_records=0


What I saw:
Parsing stopped early
Program continued normally
No clear error in stats output
This is a silent failure without proper logging.

Test 4: Memory Leak Pattern (4 Records)
Command:
./dataproc-agent test_normal_4records.bin

Output (important lines):

[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:1
[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:3


What I saw:
Memory leaked at indices 1 and 3
Freed at indices 0 and 2
Leak pattern is consistent

Test 5: FAST_MODE (No Crash Without ASan)
Command:
DATAPROC_FAST=1 ./dataproc-agent crash_fast_mode_oob.bin

Output (important lines):

[WARN]INSTR:FUZZER_BUG:off_by_one_read_imminent
[STATS] records_processed=1 invalid_records=0


What I saw:
Off-by-one read happens
Program does NOT crash
Bug stays hidden

Test 6: FAST_MODE with ASan (Crash)
Command:
DATAPROC_FAST=1 ./dataproc-agent-asan crash_fast_mode_oob.bin

ASan Error:

ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 5
#1 process_record memory.c
#2 main main.c


What I saw:
One byte read past buffer
ASan detects the crash
Bug is invisible without sanitizer

Test 7: Oversized Length (Silent Failure)
Command:
./dataproc-agent silent_failure_oversized.bin

Output (important lines):

[WARN]INSTR:SILENT_FAILURE:oversized_length_accepted
[STATS] records_processed=1 invalid_records=0


What I saw:
Record length = 65535 accepted
Record counted as valid
No error shown to user