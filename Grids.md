# Grids

Raytrace works in cells. A cell is a cube of blocks; when a player sees any part of it, the whole cell becomes real for that
player. The cell size is the single setting that decides how precise the protection is, how much CPU it costs and how much
bandwidth it uses - everything else is tuning around it.

There are two grids, and they are independent:

| Grid | Option | What it is |
| --- | --- | --- |
| Terrain | `grids.blocks.size` | the cube of blocks that turns real at once, 1 to 16 |
| Entities | `grids.entities.size` | how many points across an entity's body are tested, 1 to 16 (8 means up to 8x8 = 64 rays) |

## How a cell becomes real

1. The player's eye casts a pattern of rays (`target-total-rays`) in every direction.
2. Every cell a ray passes through is marked visible for that player, as long as the ray went through no more than
   `occlusion-grace-blocks` solid blocks.
3. The real blocks of those cells are sent to the client as a normal multi-block change.
4. When the player stops moving, the pattern is refined with shifted rays, and far surfaces the rays only grazed are followed cell
   by cell. After that, scanning pauses until the player moves, turns or breaks a block.

So a cell is the unit of "how much does a glance reveal". Size 4 reveals a 4x4x4 cube around the spot the player looked at; size 16
reveals a whole chunk section.

## Choosing the block size

| Size | Blocks per cell | Cells per chunk section | Precision | Cost |
| --- | --- | --- | --- | --- |
| 4 | 64 | 64 | highest: a glance reveals a small pocket | 8x the cells of size 8, so 8x the block packets and more rays |
| 8 | 512 | 8 | good: the default | the reference point, 2800 rays measured for it |
| 16 | 4096 | 1 | coarse: a glance reveals a whole section | cheapest: fewest cells, fewest packets |

The trade is not only CPU. A coarse grid also means a **bigger area turns real at once**, so a player standing in a cave sees
shallow ores next to the wall sooner. A fine grid hides more, but every reveal is a burst of block changes.

## Presets

The numbers below are starting points, not measurements. The only measurement that matters is your server's MSPT and what
`/raytrace why` shows for a cell that should be hidden.

### 4x4x4 - precise

```yaml
grids:
  blocks:
    size: 4
    target-total-rays: 8000      # cells are half as wide, so rays must be twice as dense in each axis
    max-scan-micros: 3000
    max-scan-micros-per-tick: 12000
    max-steps-per-scan: 250000
    max-revealed-blocks-per-scan: 32768   # 512 cells of 64 blocks
    scan-ticks: 2
```

Use it when shallow ores matter (a mining server, a competitive SMP) and you can afford the bandwidth. Expect noticeably more
block-update traffic than the default; a teleport can send several hundred KB.

### 8x8x8 - the default

```yaml
grids:
  blocks:
    size: 8
    target-total-rays: 2800
    max-scan-micros: 2000
    max-scan-micros-per-tick: 9000
    max-steps-per-scan: 170000
    max-revealed-blocks-per-scan: 65536
    scan-ticks: 2
```

8 divides a chunk section evenly (two cells each way), which keeps cells, rays and block packets few. This is what the shipped
`config.yml` has, and what the ray count was measured for.

### 16x16x16 - cheap

```yaml
grids:
  blocks:
    size: 16
    target-total-rays: 800       # cells are twice as wide, so a quarter of the rays covers the same directions
    max-scan-micros: 1500
    max-scan-micros-per-tick: 6000
    max-steps-per-scan: 120000
    max-revealed-blocks-per-scan: 131072  # 32 cells of 4096 blocks
    scan-ticks: 2
```

One cell per chunk section: the cheapest setting there is. Use it on a busy server where the protection is a deterrent rather than
a guarantee, or where players mostly stay on the surface. A single glance reveals a whole section, so ores right behind a cave
wall can show.

## Tuning the scan

These decide how fast far terrain catches up and how much CPU it may take. None of them can make the protection wrong: a scan that
runs out of budget simply continues on the next one.

| Option | Default | What it does |
| --- | --- | --- |
| `target-total-rays` | 2800 | rays in one full pass. Past the number that matches your cell size, more rays buy nothing |
| `max-scan-micros` | 2000 | time one player's scan may take; the rays get 70% of it, the rest closes open air between them |
| `max-scan-micros-per-tick` | 9000 | time all players' terrain scans together may take per tick - the limit that protects the server |
| `max-steps-per-scan` | 170000 | block steps per scan, a backstop that does not depend on CPU speed |
| `max-revealed-blocks-per-scan` | 65536 | blocks one scan may send to one player: a bandwidth limit, not a CPU one |
| `scan-ticks` | 2 | minimum delay between full scans; what the player looks at directly is updated every tick regardless |
| `move-threshold-blocks` | 1.2 | how far a player must move before a new scan starts |
| `yaw-threshold-degrees` / `pitch-threshold-degrees` | 6.0 / 4.0 | how far they must turn |
| `extra-view-chunks` | 1 | chunks scanned past the view distance, so chunks arriving at the edge are already real |

Rules of thumb:

- **Halve the cell size, quadruple the rays.** Angular density goes with the square of the linear size.
- **`max-revealed-blocks-per-scan` is in blocks, not cells.** The same number means 1024 cells at size 4 and 16 cells at size 16.
  Scale it with the cell volume, or a teleport at size 16 will take many scans to fill in.
- **`occlusion-grace-blocks` should equal `entities.occlusion-blocks`.** Terrain only turns real through as many solid blocks as
  entities allow; a ray that walks further does nothing useful.
- **`max-scan-micros-per-tick` is the one that matters on a busy server.** With 9000 the terrain scans never take more than about
  9 ms of a 50 ms tick, however many players move at once.

## The entity grid

| Option | Default | What it does |
| --- | --- | --- |
| `size` | 8 | sample points across the body: 8 means up to 64 rays. A clearly visible entity costs one ray |
| `scan-ticks` | 2 | how often hidden entities are rechecked; an entity is skipped while neither it nor the player moved and no block next to the line between them changed |
| `scan-radius-blocks` | 128 | only entities within this box are checked - keep it at least the server's entity tracking range |
| `occlusion-blocks` | 1 | solid blocks between the eye and the entity that hide it; also how deep terrain turns real |
| `max-scan-micros` | 500 | time one player's entity check may take |
| `max-scan-micros-per-tick` | 4000 | time all players' entity checks together may take per tick |

`size: 4` is cheap but a mob seen through a small hole may vanish. `size: 12` gives smoother edges and costs more for every
entity that is actually hidden. `occlusion-blocks: 2` keeps entities visible behind thin cover - fewer pop-ins, weaker protection.

## Common mistakes

- **Size 4 with the default 2800 rays.** The rays are too far apart for 4-block cells, so cells between them are never hit while
  the player walks. Raise `target-total-rays` together with the size.
- **`scan-radius-blocks` below the server's tracking range.** Entities farther out are never checked, so they are never hidden.
- **`surface-buffer` too high.** It keeps that many blocks of natural soil real; ores inside that band are still hidden, but a
  large buffer means a deeper real layer under the ground. `4` to `8` is the useful range, `-1` disables surface detection.
- **Raising `max-revealed-blocks-per-scan` to fix slow fill-in.** If the limit is not the one being hit, the extra budget changes
  nothing; check `max-scan-micros` and `max-steps-per-scan` first.

## Measuring

- `/raytrace why <player> <x> <y> <z>` prints the cell, whether it is real, the packet cutoffs of that column and the six
  neighbours. It is the fastest way to see whether a cell was earned or never scanned.
- Watch MSPT after a change. Terrain and entity scans have separate budgets, so a rise points at one of them.
- A player flying in a straight line is the worst case for terrain; a player standing next to a mob farm is the worst case for
  entities.