# Ridgeline — browser driving sim

Play it on GitHub Pages (or any web server). `index.html` holds the whole game; `models/` has the car models and `js/GLTFLoader.js` loads them. Opened straight from disk the models can't load (browser security), so the game falls back to its built-in car shapes.

- Rigid-body car with raycast suspension, slip-based tires, 5-speed auto, nitrous, zone damage with body deformation
- Worlds: hills, flat, mountains, dunes, a drag-strip runway with live 0–60 / ¼-mile timing, and a six-lane highway full of traffic with real car-to-car collisions, wrecks and pile-ups
- Weather and time of day: clear, rain, fog, snow, ice, night, plus a 24-hour slider
- Races against tunable AI (circuit laps or ¼-mile drag)
- Everything is tunable from the Tab panel: engine, 0–60, top speed, gearing, tires, suspension, body shape, traffic density/speed/aggression, gravity, grip, damage, invincibility
- Mod scripts: paste JavaScript into the panel to change anything at runtime (`game.onFrame(fn)` for per-frame hooks)
- Highway: six lanes of traffic with rigid-body collisions, crumpling bodies, debris, skid marks, pile-ups, breakable median/guardrails/trees, drivers who climb out of wrecks, police pursuit with heat levels
- Real car models (Kenney Car Kit) for you and the traffic, working brake lights, turn signals, headlights, sirens
- Post-processing (bloom, speed blur, grading), day/night cycle with street lights and lit windows, rain-wet roads, clouds
- Cockpit view with steering wheel, gauges and a working rear-view mirror
- Airport off the highway exit: airliners taxi, take off, fly a pattern and land; a fighter jet on the apron and two airliners at the gates you can board (E) and fly with real flight physics — ISA atmosphere, lift and stall, induced and wave drag, engine spool, flaps, adverse yaw, G-limits with grey-out, landing gear and hard-landing damage — with a HUD, contrails and wingtip vortices
- Get out and walk (F): third-person on foot, run, jump, get back in the car or board the jet
- Police escalation: pursuit, gunfire from cruisers, roadblocks, a helicopter with a searchlight; auto graphics quality
- Keyboard, touch, and any gamepad (standard layout, or map the buttons once)

Controls: W/S throttle and brake, A/D steer, Space nitrous, Shift handbrake, C camera, R flip or respawn, M mute, Tab setup.

## Credits

Car models: [Kenney Car Kit](https://kenney.nl/assets/car-kit) (CC0), decoded to plain GLB. Rendering: three.js r128.
