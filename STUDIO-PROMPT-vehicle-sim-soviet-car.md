# STUDIO PROMPT — Vehicle Simulator: The Soviet Car (Interior First)
_Written Dec 3, 2026. Paste whole into a NEW Google AI Studio app. Dual-layer: Lotty's simulation language on top, Builder's Notes underneath. FROZEN once he starts pasting._

---

Build me a vehicle simulator. I am sitting in the driver's seat of a Soviet hover car — first person, always. The cockpit is Soviet steel: a riveted metal dashboard, chunky analog gauges fused with glowing LED readouts in Russian, a heavy steel steering wheel with a glowing center, toggle switches and signal lamps, red cabin light. My hands are on the wheel and they work — when I turn, my hands turn the wheel; when I brake, my foot presses the pedal and the brake lamps flare; when I drift, the car slides and settles; when I reverse, the R lamp lights and the car glides backward. The car floats — easy, smooth, a gentle bob over the ground, soft acceleration, soft drift. Driving it is fun. Outside the windshield: a small desert test ground at dusk, flat sand, a few marked pads and cones and low blocks to weave around, and far away the glow of a neon city I cannot reach yet. One car. One seat. The feel is everything.

## Builder's Notes (exact build contract)

- **Scope — this build ONLY:** one vehicle (the Soviet hover sedan), its full first-person cockpit, and one small desert test map. Do NOT build other cars, the full city, weapons, enemies, or menus beyond a title and a restart. Later phases add them.
- **Camera:** first person from the driver's seat, permanently. No third-person view, no camera toggle. Like a real car, the driver's feet stay hidden under the dashboard — the pedals live in the footwell; their motion is only glimpsed at the bottom edge of the view on a downward glance, and the dashboard lamps carry the pedal states. The hands on the wheel are always visible.
- **The car:** a boxy Soviet-steel hover sedan — no wheels, no wings; it floats on a glowing anti-gravity wash underneath. Weathered steel body, Cyrillic markings. Low-poly, light materials — this must run smooth on a Chromebook at 60 fps with minimum latency. One model only.
- **Physics — easy, smooth, floating:** hover physics with a gentle idle bob and sway; smooth acceleration and braking curves (no jerks, no instant stops); soft, forgiving drift; gentle body roll in turns; forgiving collisions (bump and slide, never flip or explode). High top speed — the skill is holding your nerve at speed, not fighting the controls.
- **Controls (keyboard AND gamepad):** accelerate = W / right trigger; brake & reverse = S / left trigger (brake to a stop, keep holding to reverse); steer = A/D or arrow keys / left stick; drift = Space / handbrake button while steering; reset car = R key. Controls must feel responsive with no input lag.
- **Automatic cockpit animations — all in first person, all driven by the actual inputs:**
  - Steering wheel rotates with steering input; the driver's hands stay on it and follow.
  - Gas pedal presses under acceleration — felt through the speedometer's response and glimpsed at the view's bottom edge, never a visible foot show.
  - Brake pedal presses under braking; red brake lamps light on the dashboard and at the rear of the car.
  - Turn signals: steering at low speed / lane-style turns blink the correct signal lamp on the dash (green arrow) and the car's exterior indicator.
  - Reverse: the R indicator lights on the dash, a white reverse lamp lights at the rear, and a small rear-view screen on the dashboard wakes up.
  - Drift: the drift lever beside the seat pulls, the body rolls, the dash sway lamp lights.
  - The analog speedometer needle and the LED speed readout always show true speed.
- **Dashboard labels are in Russian (Cyrillic)** — speed, signals, gear state (Д / Н / R style drive indicators). The dashboard IS the interface: no non-diegetic HUD overlay.
- **Test map:** one flat desert pad, roughly 400 × 400 m — a start pad, a cone slalom line, two low blocks/buildings to circle, a long straight for top speed, and the distant neon city glow + tower silhouette on the horizon (backdrop only, unreachable). Dusk light.
- **Sound (if simple):** a soft hover hum that rises with speed; signal clicks. Keep it light.
- **Proof at the end:** the app must load straight into the driver's seat, engine on, ready to drive. No setup screens.
