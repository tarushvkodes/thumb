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
