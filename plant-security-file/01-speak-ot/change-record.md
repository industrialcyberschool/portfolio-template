# Change record

<!-- This page belongs to the planned PLC change in the PLC programming module (M03). Fill it in as you go, one step at a time. Put only the course lab in it: no real plant, no passwords. -->

| | |
|---|---|
| Change | <for example "HPT band 60/90 → 65/85 in the course PLC, then back"> |
| Plant and controller | Course lab (CybICS), course PLC (OpenPLC), program `cybics` |
| Requested by / approved by | <your name> / <your name: in this lab, the plant is yours> |
| Date | <date> |
| Reason | <one sentence> |
| Expected effect | <what the plant does differently, for example "the compressor starts at about 64 and stops at 85"> |
| Way back | <for example "restore plc-original.st with Update program"> |

## Hashes

| | File | SHA-256 |
|---|---|---|
| Original hash | `plc-original.st` | `<the whole hash>` |
| Changed copy | `changed.st` | `<the whole hash>` |
| New hash (running program after the change) | `running.st` | `<the whole hash; must equal the changed copy>` |
| Restored hash (running program after the restore) | `restored.st` | `<the whole hash; must equal the original hash>` |

## Steps

| Step | What I did | Result | Time |
|---|---|---|---|
| 1 · Back up | `./lab plc-backup plc-original.st` | <the hash it printed> | <time> |
| 2 · Compare and hash | `diff` with `practice/cybICS.st`, `sha256sum plc-original.st` | <same program? same hash?> | <time> |
| 3 · Change a copy | `changed.st`: lines <…> | <the diff, in one line> | <time> |
| 4 · Update | Update program, clean compile, Start PLC | <compile log ok?> | <time> |
| 5 · Verify | one compressor cycle on the plant view, `sha256sum changed.st` | <on at …, off at …> | <time> |
| 6 · Check | `./lab check M03-E08 <original hash>` | <stage 1 passed?> | <time> |
| 7 · Restore and check | Update program with `plc-original.st`, Start PLC, `./lab plc-backup restored.st`, `sha256sum`, the check again | <stage 2 passed?> | <time> |

## What I noticed

<!-- For example: what OpenPLC logged about the change (and what it did not), and what a defender would need to see it. -->
