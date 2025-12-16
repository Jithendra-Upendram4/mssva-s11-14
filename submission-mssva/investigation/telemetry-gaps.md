Telemetry Gap Analysis – dataproc-agent

What This Is About
While testing dataproc-agent, I noticed that many things go wrong without any clear log or warning.
This file explains where the program does not log important failures and why that is a problem.
What Telemetry Exists Right Now
The program has some logging functions in telemetry.c, but they are used only in a few places.

What I saw in the code:
Some logs for header values
A few warning logs
Final stats printed at the end
But most error cases are not logged at all.

Major Telemetry Gaps I Found
1. Record Parsing Stops Silently (Important)

Where: record.c
if (fread(&records[i].type, 1, 1, fp) != 1)
    break;

What happens:
If the file ends early or is broken, parsing just stops
No warning is printed
Program continues normally

Why this is bad:
You don’t know how many records were actually read
Data can be incomplete without anyone noticing
This matched what I saw when testing truncated files.

2. Memory Allocation Problems Are Not Logged

Where: memory.c
char *buf = malloc(rec->length + 1);
if (!buf)
    return NULL;

What happens:
If malloc fails, nothing is logged
The function just returns NULL

Why this is bad:
Out-of-memory problems are invisible
Hard to debug crashes or missing output

3. Validation Failures Have No Details

Where: validate.c
if (rec->length == 0) {
    stats_inc_invalid();
    return 0;
}

What happens:
Only a counter is increased
No information about which record failed or why

Why this is bad:
You can’t tell what kind of bad data is coming in
Debugging becomes guesswork

4. Header Parsing Errors Are Ignored

Where: parser.c
fread(&hdr.version, 1, 1, fp);
fread(&hdr.record_count, 2, 1, fp);
fread(&hdr.flags, 1, 1, fp);

What happens:
Return values are not checked
If the file is corrupt or too short, garbage values are used

Why this is bad:
Program trusts bad data
No log shows header parsing failed

5. No Per-Record Progress Logs

Where: main.c
What happens:
Records are processed in a loop
No logs show progress or per-record failures

Why this is bad:
Long runs give no visibility
Failures in the middle are hard to detect
What I Learned from This
Many failures do happen, but silently
The program often continues as if nothing is wrong
Logs exist, but they don’t cover the important cases
Instrumentation made these issues visible during testing

This explains why:
Truncated files were hard to detect
Memory issues didn’t show up clearly
Some bugs looked random at first