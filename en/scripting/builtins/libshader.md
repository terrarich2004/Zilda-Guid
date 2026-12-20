# Library *shader* (`gfx.shader`)

The `shader` library (also accessible as `gfx.shader`) provides full control over OpenGL shaders from Lua scripts: binding, querying, setting uniform parameters of various types, hot recompilation with preprocessor definitions, dynamic compilation from strings, and an object-oriented `Shader` usertype.

---

## Contents
- [Single-file format (.shd / .shader)](#single-file-format-shd--shader)
- [Render States (#render_mode directive)](#render-states-render_mode-directive)
- [Preload registration in preload.json](#preload-registration-in-preloadjson)
- [Shader library functions](#shader-library-functions)
- [Shader object methods](#shader-object-methods)
- [Typed uniform setters](#typed-uniform-setters)
- [Usage Examples](#usage-examples)

---

## Single-file format (.shd / .shader)

Shaders are defined in single files with extension `.shd` or `.shader` placed inside `shaders/` directory of your content pack (e.g. `packs/mypack/shaders/water.shd`).

### Supported sections & directives:
- `#render_mode <modes>` or `[render_mode] <modes>` — configures OpenGL state pipeline (blending, depth testing/writing, culling).
- `#shared` or `[shared]` — common code inserted before both vertex and fragment stages.
- `#vertex` or `[vertex]` or `#type vertex` — vertex shader code block.
- `#fragment` or `[fragment]` or `#type fragment` — fragment shader code block.

Accurate `#line` directives are automatically inserted so that GLSL compiler warnings and errors refer to exact lines of the original file.

---

## Preload registration in preload.json

Register shaders in your pack's `preload.json`:

```json
{
    "shaders": [
        "mypack:water",
        "mypack:fire_shield"
    ]
}
```

The engine checks:
1. `packs/mypack/shaders/water.shd`
2. `packs/mypack/shaders/water.shader`
3. Legacy separate `.glslv` and `.glslf` files

Hot-reloading is supported automatically when files are modified on disk.

---

## Shader library functions

```lua
-- Bind shader by name and apply its RenderState
shader.use(name: string)

-- Unbind active shader and restore default RenderState
shader.unbind()

-- Check if shader is loaded
shader.exists(name: string) -> boolean

-- Check if shader is currently active
shader.is_active([name: string]) -> boolean

-- Check if uniform exists
shader.has_uniform(name: string, uniform_name: string) -> boolean

-- Get Shader userdata object
shader.get(name: string) -> Shader

-- Set uniform (automatic type dispatch)
shader.set(name: string, uniform: string, value: any)
shader.set(uniform: string, value: any) -- on currently bound shader
shader.set(name: string, kv_table: table) -- batch set

-- Recompile shader with optional preprocessor definitions
shader.recompile(name: string, [defines: table<string>])

-- Compile shader dynamically from string source
local s = shader.load("name", source_code) -> Shader
```

---

## Shader object methods

```lua
local s = shader.get("mypack:water")

s:use()
s:unbind()
s:is_active() -> boolean
s:name() -> string
s:has(uniform_name: string) -> boolean
s:set(uniform_name: string, value: any)
s:recompile([defines: table<string>])
s:render_mode() -> string
```

---

## Typed uniform setters

```lua
shader.uniform_int(shader: string, uniform: string, val: number)
shader.uniform_float(shader: string, uniform: string, val: number)
shader.uniform_vec2(shader: string, uniform: string, x: number, y: number)
shader.uniform_vec3(shader: string, uniform: string, x: number, y: number, z: number)
shader.uniform_vec4(shader: string, uniform: string, x: number, y: number, z: number, w: number)
shader.uniform_mat4(shader: string, uniform: string, mat: mat4 | table)
```
