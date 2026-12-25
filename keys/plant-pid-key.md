# Key: the course plant's P&ID

This is the key to `plant-security-file/01-speak-ot/plant-pid.md`, from the episode "Reading a P&ID" (M02-E06). Annotate your copy first, then check it here.

Sources: CybICS v1.2.8, `software/OpenPLC/cybICS.st` (lines 37–60), and the course's register map (`cybics/registers.md` in the labs repository). The loop numbers are course numbering. CybICS (MIT) is an open-source project by the author of this course; OpenPLC (GPL-3.0) is an independent project, not affiliated with the course.

| Tag | What it measures or does | Loop | Which lab part plays it |
|---|---|---|---|
| PT 102 | Pressure transmitter on the gas storage tank (GST) | 102 (also the condition of PIC 101) | hwio, the simulation |
| PT 101 | Pressure transmitter on the high-pressure tank (HPT) | 101 (also feeds PIC 103) | hwio, the simulation |
| ZS 104 | Position switch: reports that the blowout valve is open (Z = position) | 104 | hwio; the PLC program does not use it |
| PIC 101 | Pressure controller for the HPT: compressor on below 60, off at 90, only while GST > 50 | 101 | the program in openplc |
| PIC 102 | Pressure controller for the GST: refill on below 60, off at 240 | 102 | the program in openplc |
| PIC 103 | Opens the system valve while HPT is above 50 and below 100 (a course tag; strictly a pressure switch function, which opens the valve inside a window) | 103 | the program in openplc |
| PV 102 | Refill valve of the GST, moved by PIC 102 | 102 | hwio, moved by a PLC output |
| PV 103 | System valve to the consumer, moved by PIC 103 | 103 | hwio, moved by a PLC output |
| PSV 104 | Pressure safety valve (blowout): opens by itself above 220, closes below 201 | 104 | hwio, mechanical in the simulation; not in the PLC |

Optional extras, for those who looked into the register map: PT 102 is the register `gst` (%MW100), PT 101 is `hpt` (%MW102), ZS 104 is `boSen` (%MW110), PV 102 is the coil `gstSig`, PV 103 is the coil `systemValve`, and the compressor is the coil `compressor`.

## Answers to the three questions

1. The final element of loop 101 is the compressor's motor. A loop ends at whatever acts on the process, and a motor that starts and stops needs no valve.
2. PSV 104, the blowout valve. It is mechanical in the simulation, so a change to the PLC program does not switch it off. The plant has no safety instrumented system.
3. Loop 101 (PIC 101: keep the compressor running) and loop 103 (PIC 103: keep PV 103 closed, so that no gas leaves the HPT). Also right: loop 101 alone, because above 100 bar PIC 103 closes the system valve by itself, so no gas leaves the HPT anyway.

## Layers of protection (episode "Safety basics")

The key to this part is in the video "Safety basics" (M02-E07).
