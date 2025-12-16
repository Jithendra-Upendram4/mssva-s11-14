Static Analysis Evidence

I read the code manually to understand what the program assumes is always true and what it never checks. These issues looked small at first, but later they matched exactly with the runtime and fuzzing behavior I saw.

MAX_RECORDS Is Not Enforced
Location: common.h, record.c
#define MAX_RECORDS 1024

But in parse_records():
record_t *records = calloc(count, sizeof(record_t));

What I noticed:
A maximum value is defined
The code never checks it
The record count from the file is trusted completely

Matched at runtime:
Large values like 65535 were accepted and processed.

fread Return Values Ignored

Location: parser.c
fread(&hdr.version, 1, 1, fp);
fread(&hdr.record_count, 2, 1, fp);
fread(&hdr.flags, 1, 1, fp);


What I noticed:
Return values of fread() are never checked
If the file is truncated, parsing still continues
No error is reported

Matched at runtime:
Truncated files caused partial parsing without any clear error.

Off-by-One Read in FAST_MODE
Location: memory.c, process_record()
memcpy(buf, rec->payload, rec->length + 1);


What I noticed:
Destination buffer is length + 1
Source buffer is only length
One extra byte is read

Matched at runtime:
This caused a heap-buffer-overflow detected only with ASan.
Memory Freed Only Sometimes
Location: main.c

if (i % 2 == 0)
    free(out);

What I noticed:
Memory is freed only for even indices
Odd-indexed records are always leaked
Program keeps running normally

Matched at runtime:
Consistent memory leaks at indices 1, 3, etc.
No Upper Bound Check on Record Length
Location: validate.c

if (rec->length == 0)
    return 0;
return 1;

What I noticed:
Zero-length is checked
Very large lengths are allowed
No maximum limit is enforced

Matched at runtime:
Records with length 65535 were accepted as valid without errors.