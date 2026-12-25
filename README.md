# Gravity Well

A falling-block puzzle game on a circular board. Pieces drop toward a glowing core
from every direction: steer them around the ring, fill a whole ring to clear it, and
keep the stack away from the rim.

**Play it at [gravitywell.carloslugones.com](https://gravitywell.carloslugones.com)**

![Gravity Well](og.png)

## How to play

- Each piece appears at a random point on the rim and falls toward the core.
- An arc on the rim shows where the next piece will appear.
- Fill all 24 cells of a ring to clear it. Everything outside it moves one ring inward.
- The game ends when a new piece no longer fits at the rim.
- The core shifts from green to red, the music grows tense and flames rise from the
  center as the stack nears the rim.

## Controls

| Action | Keyboard | Mouse | Touch |
|---|---|---|---|
| Move around the ring | `←` `→` | Point to aim | Drag to aim |
| Rotate | `↑` (`Z` to rotate back) | Wheel or right click | Tap |
| Soft drop | `↓` | | Button |
| Hard drop | `Space` | Left click | Button |
| Pause | `P` or `Esc` | | Button |
| Mute music | `M` | | |

## Features

- Circular board with 10 rings of 24 cells.
- Procedural music, synthesized in the browser, whose mood follows how close you are to losing.
- Sound effects, fire particles and a disintegrating explosion on game over.
- A demo mode where the game plays itself.
- Adjustable music and effects volume, remembered between visits.
- Keyboard, mouse and touch support.

## Run it locally

It is a single static page with no build step and no dependencies. Open `index.html`
in a browser, or serve the folder with any static server:

```sh
npx serve .
```

## Deploy

Any static host works. On Vercel, import the repository with the default settings
(no framework, no build command).

## License

[MIT](LICENSE)
