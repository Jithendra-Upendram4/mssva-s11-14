Security Reflection – dataproc-agent

What I Learned
1. Design Assumptions Can Be Wrong
I saw MAX_RECORDS defined in the code, so I thought the program was using it.
Later I realized it was never checked.
The program just trusts the number in the file header.
Evidence I saw while testing:

[SEC]record_count:65535
[WARN]INSTR:DESIGN_VIOLATION:record_count_exceeds_MAX_RECORDS
[STATS] records_processed=65535 invalid_records=65530

Lesson:
If a limit is not enforced in code, it does not protect anything.

2. Silent Failures Are Dangerous
When I tested a truncated file, the program didn’t crash.
It stopped reading records early and continued normally.
Without logs, this problem would be invisible.

Evidence:
[SEC]INSTR:partial_parse:records_expected:10
[SEC]INSTR:partial_parse:records_completed:3
[STATS] records_processed=3 invalid_records=0

Lesson:
Crashes are obvious. Silent failures are harder to notice and more risky.

3. Memory Ownership Must Be Clear
Memory is allocated in process_record() but freed only sometimes in main().
Odd-numbered records are never freed.

Evidence:
[SEC]INSTR:memory:free_called_for_index:0
[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:1
[SEC]INSTR:memory:free_called_for_index:2
[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:3

Lesson:
If it’s unclear who frees memory, leaks will happen.

4. Validation Is Incomplete
The code checks if record length is zero, but not if it is too large.
Very large values are accepted without errors.

Evidence:
[WARN]INSTR:SILENT_FAILURE:oversized_length_accepted
[SEC]INSTR:validate:suspicious_length:65535
[STATS] records_processed=1 invalid_records=0

Lesson:
Validation must check both minimum and maximum values.

5. FAST_MODE Hid a Serious Bug
The most serious memory bug only happens when DATAPROC_FAST=1 is set.
Normal testing would never find it.

ASan crash evidence:
ERROR: AddressSanitizer: heap-buffer-overflow
READ of size 5
#1 process_record src/memory.c:28

Lesson:
Optimized or special code paths need the same testing as normal paths.

Patterns I Noticed
Most bugs followed the same patterns:
Limits exist but aren’t enforced
Errors happen without logs
Memory is freed only sometimes
Validation checks only part of the problem
Special modes are rarely tested
Once I noticed this, the bugs made more sense.
Why Instrumentation Helped
Adding logs and AddressSanitizer helped me:
See memory leaks
Notice partial parsing
Understand which code paths ran
Catch bugs that didn’t crash normally
Without instrumentation, I would have missed most of these issues.