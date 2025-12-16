Security Investigation Summary – dataproc-agent

Investigation Details
Date: December 2024
Role: Security Researcher (HPRCSE Lab)
Target: dataproc-agent (C-based binary data processing tool)

Approach Used:
Manual code review
Added instrumentation (logs only, no fixes)
Dynamic testing
AddressSanitizer for memory issues

Overall Summary
I analyzed the dataproc-agent program to see how it behaves with incorrect, large, or unexpected binary inputs.
Using code reading, runtime logs, and ASan, I was able to identify all 5 required security flags.

All issues were confirmed using real program output, not assumptions.

Flag	Type	Status	How It Was Proven
FLAG 1	Design assumption broken	Confirmed	Runtime logs
FLAG 2	Telemetry gap	Confirmed	Runtime logs
FLAG 3	Memory ownership issue	Confirmed	Runtime logs
FLAG 4	Silent failure	Confirmed	Runtime logs
FLAG 5	Fuzzer-only bug	Confirmed	ASan crash
FLAG 1 – Design Assumption Broken
What Went Wrong

The program trusts the record_count value from the input file without checking it against MAX_RECORDS.
Where
record.c → parse_records()

What I Tested
./dataproc-agent design_violation_large_count.bin

What I Saw
[SEC]record_count:65535
[WARN]INSTR:DESIGN_VIOLATION:record_count_exceeds_MAX_RECORDS
[STATS] records_processed=65535 invalid_records=65530

Why This Matters
Untrusted input controls memory allocation and processing, which can lead to crashes or denial of service.

FLAG 2 – Telemetry Gap Identified
What Went Wrong
When the input file is truncated, parsing stops early without a clear error.
Where
record.c → parse_records()

What I Tested
./dataproc-agent telemetry_gap_truncated.bin

What I Saw
[SEC]INSTR:partial_parse:records_expected:10
[SEC]INSTR:partial_parse:records_completed:3
[STATS] records_processed=3 invalid_records=0

Why This Matters
Partial data is processed without warning, which hides failures from users and operators.

FLAG 3 – Memory Ownership Violation
What Went Wrong

Memory returned from process_record() is freed only for even indices.
Where
main.c → main processing loop

What I Tested
./dataproc-agent memory_leak_trigger.bin

What I Saw
[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:1
[SEC]INSTR:memory:leaked_at_index:3

Why This Matters
Memory leaks happen every run and can cause the program to consume more and more memory.

FLAG 4 – Silent Failure Detected
What Went Wrong

Records with very large lengths are accepted as valid.
Where
validate.c → validate_record()

What I Tested
./dataproc-agent silent_failure_oversized.bin

What I Saw
[WARN]INSTR:SILENT_FAILURE:oversized_length_accepted
[STATS] records_processed=1 invalid_records=0

Why This Matters
Malformed data passes validation and is treated as correct.

FLAG 5 – Fuzzer-Only Bug Explained
What Went Wrong

In FAST_MODE, the program reads one byte past the allocated buffer.
Where
memory.c → process_record()

What I Tested
DATAPROC_FAST=1 ./dataproc-agent-asan crash_fast_mode_oob.bin

ASan Output
ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 5

#1 process_record src/memory.c:28
Why This Bug Is Hard to Find
FAST_MODE is not default
Bug is only 1 byte
Program usually doesn’t crash without ASan
Instrumentation Used
I added logs only to observe behavior, not to fix issues.
Logged record counts and parse results
Logged memory free vs leak
Logged validation decisions
Logged FAST_MODE memcpy sizes
This made hidden problems visible during testing.