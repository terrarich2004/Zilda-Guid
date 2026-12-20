# *time* Library

Library for engine uptime, real system and UTC time, calendar date parsing, range validation, and seasonal/timed event scheduling.

```lua
-- Returns the time since engine startup in seconds and milliseconds.
time.uptime() -> number

-- Returns the time delta in seconds and milliseconds (time elapsed since the previous frame)
time.delta() -> number

-- Returns UTC time in seconds
time.utc_time() -> int

-- Returns UTC time in seconds with millisecond precision
time.precise_utc_time() -> number

-- Returns local (system) time in seconds
time.local_time() -> int

-- Returns the local time offset from UTC in seconds
time.utc_offset() -> int

-- Returns high-precision time in seconds (elapsed since the engine startup).
time.precise_time() -> number

-- Parses date string into Unix timestamp (seconds).
-- Supports formats "YYYY-MM-DD HH:MM:SS", "YYYY-MM-DD HH:MM", "MM-DD HH:MM", "YYYY-MM-DD", "MM-DD".
-- When the year is omitted, the current year is used. Returns nil on invalid format.
time.parse_date(date_str: string, [mode: string = "utc"]) -> int?

-- Formats a timestamp into a string following strftime rules (defaults to "%Y-%m-%d %H:%M:%S")
time.format_date(timestamp: int, [format: string], [mode: string = "utc"]) -> string

-- Checks whether current time is within [start, finish).
-- Arguments can be date strings or integer Unix timestamps.
-- Supports recurring yearly ranges (without year) and cross-year rollover.
-- mode: "utc" (default, recommended for multiplayer synchronization) or "local".
time.is_between(start: string|int, finish: string|int, [mode: string = "utc"]) -> bool

-- Registers a declarative seasonal or calendar event with start/finish lifecycle hooks
time.register_event(def: table) -> table

-- O(1) check whether registered event is currently active (zero syscalls or allocations)
time.is_event_active(id: string) -> bool

-- Returns array of IDs of currently active registered events
time.get_active_events() -> {string}

-- Forces check of all registered events (background coroutine ticks automatically every 5 seconds)
time.check_events()
```

---

## Date Range Checks (`time.is_between`)

Designed for fast, zero-allocation condition checks in gameplay scripts (world generation, mob spawning, block interactions).

### Recurring Yearly Events (omitting year):
```lua
-- Every October 31 from 00:00 to November 1 00:00:
if time.is_between("10-31 00:00", "11-01 00:00") then
    -- Halloween logic
end

-- Cross-New-Year interval (automatic year wraparound):
if time.is_between("12-31 18:00", "01-02 12:00") then
    -- New Year night
end
```

### One-Time Events (specific year):
```lua
if time.is_between("2026-10-30 12:00", "2026-11-01 12:00", "utc") then
    -- Server event launch
end
```

---

## Event Registration (`time.register_event`)

Enables mods to declare timed events with lifecycle handlers (`on_start` / `on_finish`) and event bus notifications.

```lua
-- scripts/content.lua
time.register_event({
    id = "base:halloween",
    start = "10-31 00:00",
    finish = "11-01 00:00",
    recurring = "yearly",
    timezone = "utc",

    on_start = function()
        debug.log("[Halloween] Event started! All pumpkins in the world become carved.")
    end,

    on_finish = function()
        debug.log("[Halloween] Event finished.")
    end,
})
```

### Checking in other pack scripts:
```lua
-- O(1) flag lookup, zero CPU overhead:
if time.is_event_active("base:halloween") then
    -- Spawn custom drops or decorations
end
```

Event state changes also broadcast global engine events:
* `events.emit("time:event_start", event_id)`
* `events.emit("time:event_finish", event_id)`
