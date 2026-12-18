# Ridgeline — browser driving sim

Play it on GitHub Pages (or any web server). `index.html` holds the whole game; `models/` has the car models and `js/GLTFLoader.js` loads them. Opened straight from disk the models can't load (browser security), so the game falls back to its built-in car shapes.

- Rigid-body car with raycast suspension, slip-based tires, 5-speed auto, nitrous, zone damage with body deformation
- Worlds: hills, flat, mountains, dunes, a drag-strip runway with live 0–60 / ¼-mile timing, and a six-lane highway full of traffic with real car-to-car collisions, wrecks and pile-ups
- Weather and time of day: clear, rain, fog, snow, ice, night, plus a 24-hour slider
- Races against tunable AI (circuit laps or ¼-mile drag)
- Everything is tunable from the Tab panel: engine, 0–60, top speed, gearing, tires, suspension, body shape, traffic density/speed/aggression, gravity, grip, damage, invincibility
- Mod scripts: paste JavaScript into the panel to change anything at runtime (`game.onFrame(fn)` for per-frame hooks)
- Keyboard, touch, and any gamepad (standard layout, or map the buttons once)

Controls: W/S throttle and brake, A/D steer, Space nitrous, Shift handbrake, C camera, R flip or respawn, M mute, Tab setup.

## Credits

Car models: [Kenney Car Kit](https://kenney.nl/assets/car-kit) (CC0), decoded to plain GLB. Rendering: three.js r128.
