# Research Notes — Third Thumb

## The original (Dani Clode, RCA → Cambridge Plasticity Lab)

- Worn on the ulnar (pinky) side of the palm, opposite the natural thumb.
- One flexible 3D print (NinjaFlex TPU); hand/wrist covers in rigid resin.
- Two motors on a wrist band pull Bowden-cable tendons (braided fishing
  line); the print's own tension returns it to rest.
- Two pressure sensors, one under each big toe, Bluetooth to the wrist
  unit; proportional control; battery pack worn on the arm.
- Design files are **not** open-sourced.

## The science (why it works)

- 2024 (Science Robotics): 596 exhibition visitors, ages 3–96; 98% could
  manipulate objects with the thumb within the first minute of use.
- 2026 study (Current Biology, Molina-Sanchez et al.): >100 first-time
  users distinguished materials/textures blindfolded through the
  sensor-less thumb — force/vibration transmit through the palm mount.
  After 7 days of training, brain scans showed the brain processing the
  artificial thumb more like a natural finger.

## Prior open builds

1. **laxmangordon/Third-Thumb-Project** (GitHub, MIT) — full recreation:
   SolidWorks Pack-and-Go + STLs for every part (case, base, finger,
   hinge, holster, middle, servo wheel, tip), fishing-line tendons,
   2-axis + quasi-opposition. High-school science-fair build. **Forked as
   our mechanical base.**
2. **KirillEraser — Third Thumb** (Printables #485971) — 2-year recreation
   with free STLs, BOM (PLA + TPU, PTFE 1 mm, fishing line, Arduino Nano,
   SG90) and Arduino code. No assembly instructions.
3. **Bionic Extra Thumb (B.E.T.)** (Instructables, 2024) — full 7-step
   guide, Fusion 360 CAD, printed on a Bambu P1P; flex-sensor control
   instead of toe FSRs.
4. **Táltos-oid** (half-built-robots.com, UW-Madison 2019) — supernumerary
   finger with a servo at each joint + sensing glove; honest write-up,
   comfort was the main complaint.
5. **adil.hanney — Thumb prosthetic** (Printables) — WIP tendon + spring
   wire design.

## Sources

- 3D Printing Industry / Hackster coverage of Clode's design (mechanism,
  materials, Bowden + Bluetooth toe control).
- J Neural Eng 2022;19(1):016006 — Third Thumb experimental design figure
  (two servomotors on wrist band, toe pressure sensors, arm battery).
- PopSci + Decrypt interviews with Clode (proportional toe control).

## FAQ (Dec 30, 2026)

**How strong is it?** Not very — it's a dexterity aid, not a power tool.
SG90-class servo ≈ 1.8 kg·cm stall torque; through the servo wheel and
tendon leverage, tip force lands in the low single-digit Newtons
(estimate, no published spec for Clode's). Enough to pin a bottle, phone,
or cards against the palm/fingers; not enough to crush, hang, or lift
real weight. Binding limits: tendon line, TPU flex, palm-mount slip —
in that order. Metal-gear servos + shorter tendon path buy some force.

**Could you wear two (four thumbs total)?** Mechanically yes — one per
hand. Control is the constraint: Clode's scheme spends BOTH big toes on
ONE thumb (right = flexion, left = abduction). Two thumbs need four
channels: split by foot (left foot → left thumb, right foot → right
thumb) with big-toe FSR = flexion and ball/second-toe FSR = abduction
per foot, or an ankle-tilt IMU for the second axis. Adaptation is
plausible per the single-thumb studies, but toe independence is the
bottleneck and nobody has published bilateral results; walking while
dual-controlling is where it breaks down. Seated/desk use is the
realistic case.
