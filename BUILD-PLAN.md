# Build Plan

1. **Bench the upstream finger.** Print laxmangordon's finger + servo
   wheel parts (TPU flex sections, PLA/PETG rigid) on the Bambu H2S.
   Thread fishing-line tendons through PTFE guides; drive from one servo
   on the bench supply. Verify curl range and return spring.
2. **Wrist unit.** Two servos + XIAO ESP32C3 on a printed wrist band;
   5 V from the arm power bank. Map servo angle → tendon pull on both
   axes (flexion, abduction).
3. **Toe unit.** Two FSR-402s in foam insoles under the big toes; second
   ESP32 reads both via voltage dividers, streams over BLE. Calibrate
   per-foot min/max; deadband at rest so standing doesn't actuate.
4. **Integrate.** Proportional map FSR → servo target with rate limiting;
   failsafe: BLE link loss = servos relax.
5. **Wear test.** Grip tasks from the Cambridge protocol (tape rolls,
   bottle opening). Iterate palm-mount comfort — the known weak point in
   every prior build.

## Open decisions

- Toe FSR (faithful to Clode) vs flex-sensor glove (B.E.T. style) —
  defaulting to toe FSR; it's the studied configuration.
- One ESP32 wired ankle→wrist vs two-board BLE — defaulting to BLE.
- Print upstream geometry as-is first; redesign only after a wear test.

## Strength upgrade path (decided Dec 30, 2026)

One thumb only. Goal: more tip force WITHOUT a big gear ratio (no slow
thumb). In order:

1. **Fix the losses first (free).** Delivered force is what's lost on the
   way: Bowden friction (keep bend radii large, PTFE liners), TPU body
   flex eating the pull (rigid PETG segments + TPU hinge inserts, as the
   upstream design does, instead of an all-flex print), and palm-mount
   slip — the mount is the #1 bottleneck; more torque just slips it
   sooner unless it's strapped properly.
2. **Upgrade the servo class, not the gearing.** ✅ DECIDED + spec'd in
   the BOM (Dec 30, 2026): 7.4 V HV servos, target ≥15 kg·cm at
   ≤0.10 s/60° (vs SG90's 1.8 kg·cm at 0.12 s/60°), on a 2S LiPo rail
   with a 5 V BEC for the boards. Torque AND speed both rise with
   voltage — this is the main buy.
3. **Shrink the spool.** Tendon force = torque / spool radius. The thumb
   needs only ~35 mm of tendon travel, so run the smallest spool that
   still covers travel across the servo's full sweep — free force,
   no speed cost at the tip.

## TODO — for Claude (Tarushv, Dec 30, 2026)

1. **Firmware rewrite:** replace the upstream Pico code's EMG threshold
   input with proportional toe-FSR control (right toe = flexion,
   left toe = abduction). Keep the servo half (two servos, 20–160°
   limits). Per BUILD-PLAN step 3: per-foot calibration + rest deadband.
2. **Lego-style assembly instructions:** design a good-looking,
   step-by-step instruction booklet (Lego manual style: numbered steps,
   parts callouts per step, exploded views) for assembling the printed
   parts + electronics. Source geometry: upstream STLs/SolidWorks in
   `upstream-third-thumb-project/`; assembly reference: fingerPREVIEW.zip
   and projectPhotos/.

3. **Servo spool resize (design task, not a quick edit):** remodel the
   upstream `servoWheel` at ~half its stock radius so tendon force
   doubles, verifying the smaller spool still delivers ≥35 mm of tendon
   travel across the servo's usable sweep. Source: SolidWorks in
   `upstream-third-thumb-project/all3DModels/servoWheel/`.
4. **Palm-mount strap redesign (design task):** the mount is the #1
   strength bottleneck (it slips before anything else fails). Design a
   wider, two-strap mount that locks against the palm heel so the HV
   servo's torque reaches the object instead of rotating the mount.

## Power budget (decided Dec 30, 2026)

- Pack: 2S LiPo 2,000 mAh (14.8 Wh), bought as a swappable pair.
- Runtime estimates (unmeasured): ~4–8 h active use per pack; most of
  a day intermittent — IF the firmware powers the servos down at rest
  (see firmware TODO: rest deadband must also cut servo power, the
  single biggest battery decision in the build). The ESP32s are minor
  (~50–80 mA avg over BLE); the servos, especially holding torque,
  dominate the budget.
