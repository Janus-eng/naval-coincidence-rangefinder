# Naval Coincidence Rangefinder

A WWII naval coincidence rangefinder simulator, with fire control, a tactical
plot, modular damage and a battle log — all in a single self-contained HTML
file. No build step, no libraries, no network access: double-click and it runs.

二战海军合像测距仪模拟器：测距仪 → 火控台 → 战术海图 → 模块化损伤 → 战斗日志，
全部打包在一个 HTML 文件里。无依赖、无需联网，双击即开。

## Features / 功能

- **Coincidence rangefinder / 合像测距仪** — circular eyepiece split down the
  middle; drag the slider until the two half-images line up.
  Two modes: horizontal coincidence (fast, ±2% error) and vertical coincidence
  (precise, ±0.5% error).
- **Real optics / 真实光学** — on-screen ship size is derived from the real
  hull length or mast height and the synced target range, so distant targets
  really do look smaller. Feeding the wrong mast height into the vertical mode
  gives a proportionally wrong range.
- **Fire control / 火控** — time of flight, elevation, lead angle and total aim
  from range, target speed and course; AP/HE shell selection.
- **Tactical plot / 战术海图** — the target manoeuvres, turns under rudder and
  is driven back by chart boundaries, so its range keeps changing.
- **Modular damage / 损伤模型** — magazine, engine room, main turret and bridge,
  each with its own armour and hit points; AP penetration falls off with range.
- **Battle log / 战斗日志** — every shot, hit, penetration and module kill.

## Play online / 在线玩

<https://janus-eng.github.io/naval-coincidence-rangefinder/>

## Files / 文件

| File | Language | Units |
|------|----------|-------|
| `naval-coincidence-rangefinder-en.html` | English | Imperial (yd / ft / kn) |
| `naval-coincidence-rangefinder.html` | 中文 | 公制 (m / 节) |

Both files are fully self-contained — the ship silhouettes are embedded as
base64 PNGs, the rest is Canvas drawing.

## Playing / 玩法

1. Open either HTML file in any modern browser (phone or desktop).
2. Pick a coincidence mode, then drag the offset slider (or scroll over the
   eyepiece) until the two halves of the ship join up.
3. Hit **TAKE READING / 确认测距** to lock the range — it is fed into the fire
   control panel automatically.
4. Read the target's bearing, speed and course off the plot, compute a firing
   solution, then fire. Watch the splash and correct.

Desktop layouts (≥900px) put the eyepiece in a sticky left column and the fire
control / plot / log on the right.

## Ships / 舰种

HMS Hood, Bismarck, Yamato and USS Iowa, each with its own length, mast height,
turn radius and armour layout.

## Notes / 说明

The ship silhouettes are original Canvas art generated for this project — no
scanned photographs or third-party artwork are included.

## License

MIT — see [LICENSE](LICENSE).
