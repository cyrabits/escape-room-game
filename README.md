# The Last Record — a cozy escape room
Complete original offline desktop escape-room game. One warm vinyl café at night in a single frame: rain window with a passing train, sleeping cat, record shelves, stopped clock and a jazz poster hiding the code in plain sight.
Four locks: brass key under the cushion → locked drawer (screwdriver) → screwed vent (fuse) → record player wakes the cat, revealing the door key → door keypad (doors 19:40). Inventory with select-and-use, timer, hints, win screen, generated lo-fi jazz (WebAudio, no audio files). No horror, no network, no dependencies.
Controls: mouse click hotspots, click inventory item then where to use it; H hint, R restart, M music; keypad accepts digits + Enter.
Open game/index.html or `node serve.ts`. Entry: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
MIT license.
