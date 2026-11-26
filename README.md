# Naval Coincidence Rangefinder

**English** | [简体中文](README.zh.md)

A WWII naval coincidence rangefinder simulator with fire control, a tactical
plot, modular damage and a battle log — all in a single self-contained HTML
file. No build step, no libraries, no network access: double-click and it runs.

## Play online

<https://janus-eng.github.io/naval-coincidence-rangefinder/>

## Features

- **Coincidence rangefinder** — a circular eyepiece split down the middle.
  Drag the offset slider (or scroll over the eyepiece) until the two half-images
  line up. Two modes: horizontal coincidence (fast, ±2% reading error) and
  vertical coincidence (precise, ±0.5% error).
- **Real optics** — the on-screen size of the target is derived from its real
  hull length or mast height and from the live range on the plot, so distant
  ships really do look smaller. Feeding a wrong mast height into the vertical
  mode returns a proportionally wrong range.
- **Fire control** — time of flight, elevation, lead angle and total aim from
  range, target speed and course; AP / HE shell selection.
- **Tactical plot** — the target manoeuvres, turns under rudder and is turned
  back by the chart boundary, so the range keeps changing while you shoot.
- **Modular damage** — magazine, engine room, main turret and bridge, each with
  its own armour and hit points; AP penetration falls off with range.
- **Battle log** — every shot, hit, penetration and module kill.

## Files

| File | Language | Units |
|------|----------|-------|
| `naval-coincidence-rangefinder-en.html` | English | Imperial (yd / ft / kn) |
| `naval-coincidence-rangefinder.html` | 中文 | Metric (m / kn) |

Both builds are fully self-contained: the ship silhouettes are embedded as
base64 PNGs and everything else is drawn on Canvas.

## How to play

1. Open either HTML file in any modern browser — phone or desktop.
2. Pick a coincidence mode, then drag the offset slider until the two halves of
   the ship join up.
3. Press **TAKE READING** to lock the range; it is fed into the fire control
   panel automatically.
4. Read the target's bearing, speed and course off the plot, compute a firing
   solution, then fire. Watch the splash and correct.

On desktop (≥900 px) the eyepiece sits in a sticky left column with fire
control, plot and log on the right.

## Ships

HMS Hood, Bismarck, Yamato and USS Iowa — each with its own length, mast height,
turn radius and armour layout.

## Notes

The ship silhouettes are original Canvas art made for this project. No scanned
photographs or third-party artwork are included.

## License

MIT — see [LICENSE](LICENSE).
