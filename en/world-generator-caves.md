# Adaptive caves and entrances

See [World generator](world-generator.md) for terrain settings. New `base:landscape` worlds use adaptive caves across the full vertical range. Existing saves and worlds created with legacy terrain retain the previous algorithm. The save records this choice.

## Enable adaptive caves

Set `enabled = true` and `adaptive = true` under `[caves]` in your generator TOML. Adaptive generation is opt-in. Check `CAVES_V2` in Luau before enabling replacements for existing underground generation. Skip any redundant carving in `generate_vertical_section` while it is true.

| Setting | Meaning |
| --- | --- |
| `tunnel-cover` | Minimum rock layers around a tunnel, from 2 to `chamber-cover`. Default 5 |
| `chamber-cover` | Minimum cover for large halls, from `tunnel-cover` to 14. Default 12 |
| `water-cover` | Protection near wet terrain, 2–15 blocks. Default 11 |
| `fissures`, `galleries`, `worms`, `shafts`, `vaults` | Enable cracks, layered passages, branching paths, deep shafts and large vaulted chambers. Each defaults to true |
| `cheese-caves`, `spaghetti-caves` | Enable chambers and dual-noise tunnels. The existing noise scales, radius, chamber threshold and column controls still apply |
| `surface-openings` | Allow planned and mask-based entrances. Automatic entrances require a registered profile |
| `water-level` | Maximum height of sources on damp floors. The source and all four horizontal neighbors need solid ground below. Water can spread after generation |
| `water-block`, `floor-block` | Block names for water and sediment. Use empty strings to disable either replacement |

The bottom layer is protected. The old `min-height`, `max-height`, `surface-cutoff`, `surface-entrance-scale` and `surface-entrance-threshold` only affect legacy carving.

## Register an entrance

Register during initialization in your generator or in a pack's `scripts/worldgen.lua`.

```lua
if CAVES_V2 then
    worldgen.register_cave_entrance("example:high_cleft", {
        generator = "base:landscape",
        shape = "cleft",
        min_y = 140,
        min_slope = 0.9,
        min_spacing = 112,
        width = 5,
        height = 10,
        length = 32,
        weight = 1.5
    })
end
```

- Omit `generator` for all adaptive generators. Use a unique ID. Available shapes are `arch` (default), `cleft`, `ledge`, `sinkhole`, `rubble` and `ravine`.
- `min_y` and `max_y` are inclusive integer mouth elevations, defaulting to world limits. `min_slope` and `max_slope` default to 0 and 128. A slope of 1 rises approximately one block per horizontal block.
- `width` and `height` are nominal full dimensions from 4 to 14, defaulting to 6 and 5. `length` is the initial search distance, 20–40 blocks, default 32.
- `min_spacing` is an integer from 48 to 4096, default 48. It sets candidate spacing for this profile. Different profiles may use different grids. Flat areas use sparser grids. `weight` is a relative selection weight from 0.001 to 1000, default 1.
- `near_water = true` requires a wet sample on a ring at 16, 24 or 32 blocks. The passage itself must clear the water protection zone.

The planner searches uphill for a connection with headroom and a continuation in the built-in noise field. Curved worm paths and custom shapes alone cannot serve as destinations. Subsequent pack changes can block an accepted passage.

## Add a chamber across sections

```lua
worldgen.register_cave_type("example:hall", {
    generator = "base:landscape",
    priority = 10,
    generate = function(ctx, field)
        local x, y, z = 32 - ctx.x, -48 - ctx.y, -16 - ctx.z
        if x < -14 or x > 29 or y < -7 or y > 22 or z < -10 or z > 25 then
            return
        end
        local hall = DensityMap(16, 16, 16)
        hall:ellipsoid({x, y, z}, {12, 5, 8})
        field.values:max(hall.values)
    end
})
```

`register_cave_type` registers a `cave_density` modifier with standard `priority` and `after` ordering. Coordinates are local, 0–15. Subtract the world origin of each section to evaluate the same shape on both sides of a boundary.

1. `density` receives `ctx.blocks` after terrain filling and section scripts.
2. `cave_density` and `cave_entrances` receive `ctx.cave_density` and `ctx.cave_entrances` instead of block IDs. Modify the supplied maps in place. Positive values request excavation. Fully aerial sections may be skipped.
3. Entrance requests bypass ordinary rock cover. Water and bottom protection remain. Cleanup samples neighboring sections from the original native field before pack changes.
4. `cave_cleanup`, `caves`, `ores` and `cave_decoration` receive writable `ctx.blocks` in that order. Direct edits can overwrite protected layers. Structures and vegetation are applied later.

The new `cave_` stages only run when `CAVES_V2` is true. Use `worldgen.register_modifier` to register handlers.

## Section data

- `ctx:get_surface_height(x,z)` aliases `get_height`. `get_water_level(x,z)` reads local water elevation.
- In adaptive sections, `ctx:get_surface_distance(x,y,z)` measures Chebyshev distance to exterior space before carving, capped at 16. Air returns 0 and surface rock returns 1. `get_rock_thickness(x,y,z)` counts complete protective layers from 0 to 15.
- `get_surface_normal(x,z)` returns a three-element unit vector. `get_relief(x,z,r)` measures height range in a square of radius r cells. Both use the current map bounds, as does `get_slope`.
- `get_geology(x,z)` and `get_mountain_factor(x,z)` default to zero. Section copies in `ctx.maps` include `mountain`, `geology`, `slope`, `erosion`, `moisture`, `river` and `lake` when present.
- Call `worldgen.register_section_map("example:hardness")` at initialization and assign a numeric map of the padded terrain size to `ctx.maps["example:hardness"]` during `surface`. Section handlers receive an independent, linearly interpolated 16 × 16 copy through `ctx:get_map("example:hardness")`, or nil if absent.

## DensityMap operations

`DensityMap(w,h,d)` packs X, Z, Y into `values` of size w × (h · d). Shapes overwrite the volume with positive values inside and zero on the boundary. Points are local `{x,y,z}` arrays. Operations mutate their receiver except for `clone` and `gradient`.

| Call | Result |
| --- | --- |
| `clone()` | Independent copy |
| `sphere(center,r)`, `ellipsoid(center,radii)` | Sphere or ellipsoid with positive radii |
| `plane(point,normal)` | Signed distance, positive along the nonzero normal |
| `capsule(a,b,r)`, `spline(a,b,c,d,r)` | Tube of positive radius along a segment or a cubic Bézier curve sampled in 16 segments |
| `smooth_union(other,k)`, `smooth_intersect(other,k)`, `smooth_subtract(other,k)` | Smooth combination of equal-sized volumes with k > 0 |
| `warp(dx,dy,dz,strength)` | Trilinear sampling with clamped edges and three equal-sized displacement volumes. Default strength 1 |
| `erode(r)`, `dilate(r)` | Cubic minimum or maximum filter, default radius 1 |
| `distance_transform(r)` | Euclidean distance to the closest positive cell, capped at r |
| `gradient()` | Three new derivative volumes in X, Y, Z order |

Filter radii are integers from 1 to 32. Sample an expanded volume with a margin equal to the filter radius and copy back the center to avoid seams. Use world coordinates and fixed seeds regardless of load order.
