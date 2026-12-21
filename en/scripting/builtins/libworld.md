# *world* library

```lua
-- Checks if world is open
world.is_open() -> bool

-- Returns worlds information.
world.get_list() -> tables array {
    -- world name
    name: str,
    -- world icon/preview (loading automatically)
    icon: str
    -- engine version the world was saved on
    version: {int, int}
}

-- Returns current day time in range \[0.0-1.0\] 
-- where 0.0 and 1.0 - midnight, 0.5 - noon.
world.get_day_time() -> number

-- Set day time value.
world.set_day_time(time: number)

-- Sets the specified day time cycle speed.
world.set_day_time_speed(value: number)

-- Returns the day time cycle speed.
world.get_day_time_speed() -> number

-- Returns total time passed in the world.
world.get_total_time() -> number

-- Returns world seed.
world.get_seed() -> int

-- Returns generator name.
world.get_generator() -> str

-- Current generator's biome name, e.g. "forest". Block coordinates are
-- rounded down. The query does not load chunks. Without arguments, uses
-- the local player's position or returns nil if there is no local player.
world.get_biome(x: number, z: number) -> string
world.get_biome() -> string?

-- Returns the inclusive vertical bounds (minY, maxY) and section height in blocks (16).
world.get_vertical_bounds() -> int, int, int

-- Checks the existence of a world by name.
world.exists(name: str) -> bool

-- Checks if the current time is daytime. From 0.333(8am) to 0.833(8pm).
world.is_day() -> bool

-- Checks if the current time is nighttime. From 0.833(8pm) to 0.333(8am).
world.is_night() -> bool

-- Returns the total number of chunks loaded into memory
world.count_chunks() -> int

-- Returns the compressed chunk data to send.
-- If the chunk is not loaded, returns the saved data.
-- Currently includes:
-- 1. Voxel data (id and state)
-- 2. Voxel metadata (fields)
-- 3. Additional vertical sections outside Y = 0…255
-- Pass the complete buffer to world.set_chunk_data or world.save_chunk_data.
world.get_chunk_data(x: int, z: int) -> Bytearray or nil

-- Replaces a loaded chunk with the packet contents.
-- Returns false if the chunk is unloaded, true on successful replacement.
world.set_chunk_data(
    x: int, z: int,
    -- compressed chunk data
    data: Bytearray
) -> bool

-- Replaces chunk data, including for unloaded chunks.
-- Updates the live chunk if it is loaded. Changes reach disk on world save.
world.save_chunk_data(
    x: int, z: int,
    -- compressed chunk data
    data: Bytearray
)

-- Casts a ray from the start point in the dir direction.
world.raycast(
    params: table {
        [==[ required parameters ]==]
        -- starting point
        start: vec3,
        -- ray direction vector
        dir: vec3,
        -- maximum distance
        distance: number,

        [==[ additional parameters (entities) ]==]
        -- consider entities
        entities: bool = true,
        -- uid of the ignored entity
        ignore_uid: number = 0 (ENTITY_NONE),
        -- id of the entity types used for filtering
        filter_entities: table<string|number> = nil,
        -- exclusion filtering mode:
        --   if true, filter_entities defines the list of ignored entity types
        entities_exclusion: bool = false,
        -- include entities with selectable=false
        nonselect_entities: bool = false;

        [==[ additional parameters (blocks) ]==]
        -- id of the block types used for filtering
        filter_blocks: table<string|number> = nil,
        -- exclusion filtering mode:
        --   if true, filter_blocks defines the list Ignored
        blocks_exclusion: bool = true,
        -- include blocks with selectable=false
        nonselect_blocks: bool = false;
    }
) -> {
    block: int or nil, -- block id
    entity: int or nil, -- entity uid
    endpoint: vec3, -- ray touchpoint
    iendpoint: vec3 or nil, -- position of the block touched by the ray
    length: number, -- ray length
    normal: vec3, -- normal vector of the surface touched by the ray
} or nil if the ray did not touch a block or entity
```

## Chunk data packets

`world.set_chunk_data` and `world.save_chunk_data` raise an error for malformed
packets. Packets with vertical data replace the additional sections. Older packets without vertical data leave
those sections in place. Inventories stay in the destination world and are
retained where the same inventory-bearing block still occupies the cell. Use
matching engine builds when exchanging packets between worlds.

## Batched block edits

```lua
world.begin_edit()
world.fill(corner_a: vec3, corner_b: vec3, block: string | int) -> int
world.end_edit()
```

`world.fill` fills a cuboid between two integer block positions. Both corners
are inclusive and can be given in either order. Pass a block name such as
`"base:stone"` or a numeric block ID. The function sets the default block state
and returns the number of changed cells. Cells already holding that block in
its default state are skipped.

A fill checks the entire area before writing. It raises an error for invalid
coordinates, volumes above 1,048,576 cells, unloaded chunks, or an extended
block in the area or as the replacement. A single fill can be called directly.

```lua
local changed = world.fill({0, 64, 0}, {15, 64, 15}, "base:stone")
```

Open a batch to group multiple fills or `block.set` calls. Blocks change
immediately. When the batch closes, duplicate neighbor updates are combined
and lighting changes are queued. `world.begin_edit()` raises an error if a
batch is already active. `world.end_edit()` requires an active batch.

Close the batch in the same callback. Use `pcall` so the batch is closed even
if a fill fails. Earlier changes in the batch stay applied. The engine closes
any batch left open on a subsequent world update or save.

```lua
world.begin_edit()
local ok, err = pcall(function()
    world.fill({0, 64, 0}, {15, 64, 15}, "base:stone")
    world.fill({0, 65, 0}, {15, 67, 15}, "core:air")
end)
world.end_edit()

if not ok then
    error(err)
end
```
