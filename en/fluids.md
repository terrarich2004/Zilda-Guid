# Flowing blocks

Add a `fluid` object to an unrotated single-cell block. This enables translucent rendering, permeable physics and the core:liquid tag. The tag alone keeps static behavior. See `res/content/base/blocks/water.json`.

```json
{
    "texture": "syrup",
    "replaceable": true,
    "selectable": false,
    "light-passing": true,
    "fluid": {
        "simulation": "classic",
        "tick-delay": 12,
        "fall-delay": 4,
        "max-level": 6,
        "level-drop": 2,
        "slope-search-distance": 3,
        "source-formation": false,
        "opacity": 0.9,
        "textures": { "still": "syrup", "flowing": "syrup_flow" },
        "physics": { "drag": 0.65, "buoyancy": 0.8, "flow-force": 0.01 }
    }
}
```

Supply both textures or omit textures to reuse the block texture. Opacity multiplies texture alpha. Drag is velocity retained per 1/20 second when immersed. Buoyancy compensates gravity. Set flow-force to zero to disable current forces. Use the block properties permeable-lift and sink-speed for swimming.

- **classic** prioritizes downward movement. Level zero without falling is a source. A horizontal step adds level-drop until max-level (1–7). The slope search radius is 0–8. Enable source-formation to require source-neighbors (1–4, default 2) horizontal sources. By default source-requires-support also requires an obstacle or source below.
- **finite** transfers max-level + 1 − level units down and shares remaining volume with lower neighbors. A full cell can drain. Classic source and slope rules do not apply.
- **custom** calls the block script's on_scheduled_tick(x,y,z) on activation. Implement movement with the functions below.

### Timing

`tick-delay` defaults to 5 world ticks. In `classic` mode, `fall-delay` sets the automatic update interval for cells already marked as falling. It defaults to `tick-delay`. Both accept 1–120000 ticks. The `finite` and `custom` modes ignore `fall-delay`. An explicit `fluid.schedule_update` uses its own delay.

For `base:water`, the first step from a source and each horizontal step take 3 ticks (150 ms). A falling column updates every tick (50 ms), including its first spread on impact. Further horizontal steps use 3 ticks again. Queued updates can take longer under load. Intervals below 5 ticks also speed up the moving texture in `classic` mode. Set `physics.flow-force` separately to control how strongly the current pushes bodies.

## Luau

```lua
fluid.set_source(x, y, z, block.index("base:water"))
local s = fluid.get(x, y, z)
if s then print(s.id, s.level, s.falling, s.source, s.contained, s.height) end
```

Height is measured at the cell center. fluid.get returns nil outside liquid. Use fluid.is_source and fluid.get_flow for source status and current direction. fluid.set_source, fluid.set_level(x,y,z,level,falling?) and fluid.remove return true when the cell changes.

fluid.schedule_update(x,y,z,delay) and block.schedule_tick(x,y,z,delay) use independent queues for fluid simulation and the block's on_scheduled_tick handler. A world runs at 20 ticks per second. The earliest deadline wins per channel and position. Native fluid simulation and Luau callbacks each process up to 1024 jobs per tick. Native fluids share a soft 2 ms frame budget. Excess work carries over to later frames, including when lighting falls behind. Jobs skip missing cells and changed block IDs. Loading a section wakes exposed sources and streams. Script timers are transient.

Four user bits starting at offset (0–4, default 0) store level and falling. Keep variant bits separate. Zero state in existing saves becomes a classic source. Raw block.set replaces the complete state.

Add `"waterloggable": "base:water"` to a single-cell opaque-pass host with user bit 7 free. Placing it in the specified classic source retains the source. Breaking the host releases it. Fill and drain with fluid.set_source and fluid.remove. Partial streams cannot enter a host.
