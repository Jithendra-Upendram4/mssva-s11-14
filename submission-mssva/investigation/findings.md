Security Findings – dataproc-agent

Finding 1: Record Count Is Trusted Blindly
Title: Header record_count is never limited
Flag: Design Assumption Broken
Location: record.c:parse_records()

What I did:
I checked how record_count from the file header is handled.

What I found:
The code defines MAX_RECORDS = 1024, but it never checks it. Whatever number is in the file header is trusted and used directly in calloc().

Why this is a problem:
The design assumes record_count will always be reasonable. That assumption breaks easily with crafted input.

Impact:
Huge memory allocation
Possible DoS
Design limit exists but is ignored

Real Evidence (captured from terminal):
```
dataproc-agent starting...
[SEC]record_count:65535
[SEC]flags:0
[SEC]INSTR:main:header_record_count:65535
[SEC]INSTR:main:header_flags:0
[WARN]INSTR:DESIGN_VIOLATION:record_count_exceeds_MAX_RECORDS
[SEC]INSTR:parse_records:count_requested:65535
[SEC]INSTR:parse_records:total_parsed:65535
[STATS] records_processed=65535 invalid_records=65530
dataproc-agent done.
```

Command used:
```bash
./dataproc-agent evidence/fuzzing/design_violation_large_count.bin
```

Finding 2: Parser Stops Early Without Proper Logging
Title: Partial parsing happens silently
Flag: Telemetry Gap Identified
Location: record.c:parse_records()

What I did:
I tested with a truncated file where the header claims more records than actually exist.

What I found:
When fread() fails, the loop just breaks. Originally there was no clear log saying parsing stopped early or how many records were read.

Why this is a problem:
The program keeps running with incomplete data and gives no clear signal that something went wrong.

Impact:
Silent data loss
Hard to debug production issues
System looks “successful” but isn’t

Real Evidence (captured from terminal):
```
dataproc-agent starting...
[SEC]record_count:10
[SEC]flags:0
[SEC]INSTR:main:header_record_count:10
[SEC]INSTR:main:header_flags:0
[SEC]INSTR:parse_records:count_requested:10
[WARN]INSTR:TELEMETRY_GAP:fread_type_failed
[SEC]INSTR:partial_parse:records_expected:10
[SEC]INSTR:partial_parse:records_completed:3
[SEC]INSTR:parse_records:total_parsed:3
[STATS] records_processed=3 invalid_records=0
dataproc-agent done.
```

Command used:
```bash
./dataproc-agent evidence/fuzzing/telemetry_gap_truncated.bin
```

Finding 3: Memory Is Only Freed for Even Records
Title: Half the allocated memory is never freed
Flag: Memory Ownership Violation
Location: main.c:main()

What I did:
I tracked allocations returned by process_record().

What I found:
Memory is freed only when i % 2 == 0. For odd indices, free() is never called.

Why this is a problem:
Ownership is unclear. The function always allocates memory, but the caller frees it only sometimes.

Impact:
Guaranteed memory leaks
Heap usage grows over time
ASan confirms the leak

Real Evidence (captured from terminal):
```
dataproc-agent starting...
[SEC]record_count:4
[SEC]flags:0
[SEC]INSTR:main:header_record_count:4
[SEC]INSTR:main:header_flags:0
[SEC]INSTR:parse_records:count_requested:4
[SEC]INSTR:parse_records:total_parsed:4
[SEC]INSTR:main:processing_record_index:0
[SEC]INSTR:memory:free_called_for_index:0
[SEC]INSTR:main:processing_record_index:1
[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:1
[SEC]INSTR:main:processing_record_index:2
[SEC]INSTR:memory:free_called_for_index:2
[SEC]INSTR:main:processing_record_index:3
[WARN]INSTR:MEMORY_LEAK:out_not_freed_for_odd_index
[SEC]INSTR:memory:leaked_at_index:3
[STATS] records_processed=4 invalid_records=0
```

Command used:
```bash
./dataproc-agent evidence/fuzzing/memory_leak_trigger.bin
```

Finding 4: Oversized Records Are Accepted Without Warning
Title: Record length has no upper bound check
Flag: Silent Failure Detected
Location: validate.c:validate_record()

What I did:
I checked what validation actually verifies.

What I found:
The code only rejects length == 0. Large values like 65535 are accepted without any warning.

Why this is a problem:
The system silently accepts abnormal data and continues processing it.

Impact:
Large memory usage
Risky memcpy operations
No alert that data is suspicious

Real Evidence (captured from terminal):
```
dataproc-agent starting...
[SEC]record_count:1
[SEC]flags:0
[SEC]INSTR:main:header_record_count:1
[SEC]INSTR:main:header_flags:0
[SEC]INSTR:parse_records:count_requested:1
[WARN]INSTR:TELEMETRY_GAP:payload_read_incomplete
[SEC]INSTR:partial_payload:expected:65535
[SEC]INSTR:partial_payload:actual:100
[SEC]INSTR:parse_records:total_parsed:1
[SEC]INSTR:main:processing_record_index:0
[WARN]INSTR:SILENT_FAILURE:oversized_length_accepted
[SEC]INSTR:validate:suspicious_length:65535
[SEC]INSTR:validate:reasonable_max:4096
[STATS] records_processed=1 invalid_records=0
```

Command used:
```bash
./dataproc-agent evidence/fuzzing/silent_failure_oversized.bin
```

Finding 5: FAST_MODE Causes a One-Byte Overread
Title: FAST_MODE memcpy reads past payload
Flag: Fuzzer-Only Bug Explained
Location: memory.c:process_record()

What I did:
I enabled DATAPROC_FAST=1 and ran fuzzed inputs with ASan.

What I found:
FAST_MODE copies length + 1 bytes from a buffer that only has length bytes. This causes a one-byte heap over-read.

Why this is fuzzer-only:
FAST_MODE is not default
One-byte over-read often doesn’t crash
ASan + fuzzing is needed to catch it

Impact:
Undefined behavior
Possible data leak
Crash under sanitizers

Real ASan Evidence (captured from terminal):
```
dataproc-agent starting...
[INFO]FAST_MODE enabled
[SEC]record_count:1
[SEC]flags:0
[SEC]INSTR:main:header_record_count:1
[SEC]INSTR:main:header_flags:0
[SEC]INSTR:parse_records:count_requested:1
[SEC]INSTR:parse_records:total_parsed:1
[SEC]INSTR:main:processing_record_index:0
[WARN]INSTR:FUZZER_BUG:fast_mode_memcpy_triggered
[SEC]INSTR:memcpy:dest_size:5
[SEC]INSTR:memcpy:src_size:4
[SEC]INSTR:memcpy:copy_size:5
[WARN]INSTR:FUZZER_BUG:off_by_one_read_imminent
=================================================================
==533==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x502000000034
READ of size 5 at 0x502000000034 thread T0
    #0 memcpy
    #1 process_record src/memory.c:28
    #2 main src/main.c:47

0x502000000034 is located 0 bytes after 4-byte region
SUMMARY: AddressSanitizer: heap-buffer-overflow in memcpy
==533==ABORTING
```

Command used:
```bash
DATAPROC_FAST=1 ./dataproc-agent-asan evidence/fuzzing/crash_fast_mode_oob.bin
```

Crash input (hex): `01 00 00 00 00 00 00 00 01 04 41 41 41 41`