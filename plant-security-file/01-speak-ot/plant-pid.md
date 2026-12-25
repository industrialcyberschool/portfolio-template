# The course plant's P&ID

This page belongs to the first milestone, Speak OT. It comes from the episode "Reading a P&ID" in the module on industrial automation fundamentals.

![P&ID of the course plant](plant-pid.svg)

The drawing shows the simulated gas plant of the course lab (CybICS). The course drew it from the PLC program and the register map. The loop numbers are course numbering, not those of a real plant.

**Work only with the course plant on this page.** Never put a drawing, a tag list or an address from a real plant or an employer into your plant security file, because the file may be public.

## Your task

For each tag, write three things:

1. What it measures or does. Read the letters one by one.
2. Which loop it belongs to.
3. Which part of the lab plays it: the simulation in hwio, the program in openplc, or neither.

Then open the key (`keys/plant-pid-key.md` in this template) and check your answers. Write down what you got wrong and why.

| Tag | What it measures or does | Loop | In the lab |
|---|---|---|---|
| PT 102 | | | |
| PT 101 | | | |
| ZS 104 | | | |
| PIC 101 | | | |
| PIC 102 | | | |
| PIC 103 | | | |
| PV 102 | | | |
| PV 103 | | | |
| PSV 104 | | | |

## Three questions

1. Loop 101 has no valve. What is its final element, and why is that normal?
2. Which device on this drawing protects the high-pressure tank without the PLC?
3. Which two loops would an attacker change to raise the pressure in the high-pressure tank? Name the tags.

## Layers of protection

This part belongs to the episode "Safety basics". Next to each item, write which layer of protection it belongs to: process design, control (BPCS), alarm and operator, SIS, mechanical relief, or containment and emergency response. Write "no layer" if the item only reports. Then name the layers that have no item. The key is in the video.

| Item | Layer |
|---|---|
| The tanks | |
| PT 101, PT 102, PIC 101, PIC 103, PV 103 | |
| The GST > 50 condition, the stop button on the HMI | |
| The HMI (fuxa) | |
| PSV 104 | |
| ZS 104 | |
| Layers with no item | |

## What I learned

<!-- Two or three sentences. -->
