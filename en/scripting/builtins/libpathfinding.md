# *pathfinding* library

The *pathfinding* library provides functions for working with the pathfinding system in the game world. It allows you to create and manage agents finding routes between points in the world.

When used in entity logic, the `core:pathfinding` component should be used.

## `core:pathfinding` component

```lua
local pf = entity:get_component("core:pathfinding")

--- ...
local x = ...
local y = ...
local z = ...

--- Set the target and clear the old route when the target block changes.
--- Pass nil to clear the target and disable the agent.
pf.set_target({x, y, z})

--- Get the current target of the agent
local target = pf.get_target() --> vec3 or nil
--- ...

--- Get the current route of the agent
local route = pf.get_route() --> table<vec3> or nil

--- Set the refresh interval in component updates, rounded down with a minimum of 1.
pf.set_refresh_interval(interval: number)
```

## Library functions

```lua
--- Create a new agent. Returns the ID of the created agent
local agent = pathfinding.create_agent() --> int

--- Delete an agent by ID. Returns true if the agent existed, otherwise false
pathfinding.remove_agent(agent: int) --> bool

--- Set the agent state (enabled/disabled)
pathfinding.set_enabled(agent: int, enabled: bool)

--- Check the agent state. Returns true if the agent is enabled, otherwise false
pathfinding.is_enabled(agent: int) --> bool

--- Start a synchronous search. Returns nil if the agent is missing or disabled,
--- or if the search does not produce a route.
pathfinding.make_route(agent: int, start: vec3, target: vec3) --> table<vec3> or nil

--- Start a search that continues over subsequent updates.
--- Requests for missing or disabled agents are ignored.
pathfinding.make_route_async(agent: int, start: vec3, target: vec3)

--- Get the result of an asynchronous search.
--- Returns nil if the agent is missing, disabled, or still searching.
--- A completed search with no route returns an empty table.
pathfinding.pull_route(agent: int) --> table<vec3> or nil

--- Set the maximum number of visited blocks for the agent. Used to limit the amount of work of the pathfinding algorithm.
pathfinding.set_max_visited(agent: int, max_visited: int)

--- Set the maximum climb height in blocks.
pathfinding.set_jump_height(agent: int, height: int)

--- Set the agent width in blocks.
pathfinding.set_width(agent: int, width: number)

--- Set the agent height in blocks.
pathfinding.set_height(agent: int, height: int)

--- Adding an avoided blocks tag
pathfinding.avoid_tag(
    agent: int,
    -- tag for avoided blocks
    tag: string, [optional],
    -- cost of crossing a block
    cost: int = 10
)
```

Both searches round the start and target coordinates down to whole blocks. A new
search clears the previous result for that agent. Route points are ordered from
the endpoint back to the start, and `route.total_visited` contains the number of
visited blocks. The endpoint can be short of the requested target when the
search returns a partial route.

Synchronous search with a temporary agent.

```lua
local agent = pathfinding.create_agent()
local route = pathfinding.make_route(agent, {0, 64, 0}, {8, 64, 8})
pathfinding.remove_agent(agent)
```
