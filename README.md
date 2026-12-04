# vehicle-lab

The engine/vehicle simulator. This lab builds the vehicles — interior first.

**Build order (Lotty, Dec 3, 2026):**
1. The Soviet car — editor's pick, model #1. Interior first, in this separate engine. Soup it up and perfect it, then the next model.
2. The desert city — built in this simulator; its drive-around map IS the city (settled spec: round casino city in the desert, tower center, grid streets, oval train ring, two trains opposite, sand outside only).

**The car (settled):** boxy Soviet-steel hover sedan, floating (no wheels, no wings), repulsor glow underneath. Cockpit = Soviet steel (sketch 02): riveted dash, analog gauges + LED Cyrillic readouts, red cabin light. First person only — FPS controls, feet hidden under the dash like a real car, hands on the wheel always visible. Automatic cockpit animations for turning, braking, drifting, gas, reversing. Physics: easy, smooth, floating. Driving law zero: driving should be fun; the skill is nerve endurance at speed.

**Performance law:** ONE base model at a time; minimum latency; sized to not kill the computer (his Chromebook is the reference machine).

**Files:**
- `STUDIO-PROMPT-vehicle-sim-soviet-car.md` — the founding Studio prompt (dual-layer), frozen once pasting starts.
- `sketches/` — the design references: 01 body, 02 the picked cockpit, 03–06 cockpit animation states, 07 the city it will drive in.
