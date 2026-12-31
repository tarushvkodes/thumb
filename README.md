# thumb

A wearable robotic **third thumb** — a supernumerary sixth digit worn on the
pinky side of the hand, opposite the natural thumb, controlled proportionally
by pressure sensors under the big toes.

Inspired by Dani Clode's Third Thumb (Royal College of Art / University of
Cambridge Plasticity Lab). Clode's design files were never open-sourced, so
this project builds on the open-source recreation by **laxmangordon**
([Third-Thumb-Project](https://github.com/laxmangordon/Third-Thumb-Project),
MIT) — forked to this account as the mechanical base — and the published
research architecture.

## How it works

- **Digit:** flexible 3D-printed thumb (TPU), 2 degrees of freedom —
  flexion (curl across the palm) + abduction (lift toward the fingers).
- **Actuation:** two servomotors on a wrist band pull braided fishing-line
  tendons through the print; the TPU's elasticity returns it on release.
- **Control:** one force-sensing resistor (FSR) under each big toe.
  Right toe = flexion, left toe = abduction. Proportional: press harder,
  move further. No sensors in the thumb itself — the wearer "feels" through
  force transmitted into the palm mount (the effect the Cambridge studies
  measured).
- **Electronics:** two ESP32-class boards (wrist + ankle) over BLE;
  arm-strapped USB power bank for a clean 5 V servo rail.

## Why

The Cambridge work (>100 participants in the texture study; 596 people in
the 2024 study, 98% manipulating objects within their first minute) shows
the brain adopts an extra digit almost immediately. This is also a one-digit
spin-off of our tendon-driven hand work (hand1 / Total Kinematics).

## Repo contents

- `BOM.md` — bill of materials with street prices (~$100 all-in)
- `RESEARCH.md` — mechanism notes, prior builds, sources
- `BUILD-PLAN.md` — build sequence and open design decisions

## Status

Research + BOM complete (Dec 30, 2026). Nothing ordered. Next: print the
upstream finger parts on the Bambu H2S and bench-test the tendon drive.
