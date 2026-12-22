# Snow Rush: Avalanche

A 3D low-poly downhill game that runs in any modern browser, on phone or desktop.
Steer a rolling snowball down twelve winding alpine courses, grow it on fresh powder, and smash
snowmen, trees, cars, houses and ski lodges for combo points. Course 2 is a halfpipe race
against five snowmobiles, and three mountain courses add cliff jumps, crevasses, knife ridges and an
avalanche to outrun.

## Play

Hold the left or right half of the screen (or the arrow keys / A and D) to steer.
Space or Enter starts and pauses.

- White powder on the road grows the ball quickly; bare road melts it.
- Deep snow beside the road grows it slowly and holds your speed down.
- A red flash means you hit something bigger than the ball. Grow first, then come back for it.
- Steer into the bends, or you slide to the outside.

On a phone, use "Add to Home Screen" in the browser menu to install it as a full-screen app.

## How it is built

The game is in `index.html`, with a few pictures beside it (`panorama.jpg`, the painted mountain backdrop, and the `tex-*` textures for snow, road, trees and effects): plain JavaScript with [three.js](https://threejs.org) r128 loaded
from cdnjs, no build step. Courses, obstacles and tuning numbers are near the top of the script.
Progress is saved in the browser's local storage.

High scores are shared between players through a small Supabase table (`scores`). The key in the page is
a publishable key that can only read scores and add new ones.

To run it locally, serve the folder with any static server, for example `python3 -m http.server`.

## Credits

Inspired by Boulder Blitz: Rolling Rampage by Flying Vee Studios.
