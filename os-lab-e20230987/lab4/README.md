# Lab 4: I/O Redirection and Pipelines

- Student: gic-sok-makara (e20230987)
- Values: status=paid, other=clear

## Core 1
- grep selected the three rows starting with "paid,", cut kept the quantities (7, 5, 2), and wc -l counted 3 records.

## Core 2
- No-match input gave 0 and changed input gave 4. The comma in '^paid,' excludes paid-late.
- wc -l counts records, not the sum of quantities. >> kept the first result, while > would replace it.
- Missing file: stdout was empty, the error went to stderr, and the status was 1.
