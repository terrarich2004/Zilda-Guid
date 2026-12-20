# Model Format (.model / .mdl)

Declarative text format for describing 3D models in Zilda Engine. It is used to create models for blocks (stairs, fences, workbenches), items, and animated skeletal entities.

Supported file extensions: `.model` and `.mdl` (an equivalent XML format is also supported). Model files are placed in the `models/` directory of your content pack.

---

## Basic Syntax

The syntax is concise and easy to edit by hand. Definitions consist of directives starting with `@`:

```
@primitive attribute (value1, value2, ...) attribute2 "value3" {
    @inner_primitive ...
}
```

Unlike strict XML, the root can contain multiple top-level elements without requiring a single root wrapper tag.

Equivalent XML representation for comparison:
```xml
<primitive attribute="value1, value2, ..." attribute2="value3">
    <inner_primitive .../>
</primitive>
```

> [!NOTE]
> By default, texture coordinates are calculated automatically based on the geometry and size of the primitives. Use `region` or `region-scale` for manual adjustment.

---

## Geometric Primitives

The engine provides 3 primary primitive types: `box` (cuboid), `rect` (parallelogram / quad), `tri` (triangle), along with the `part` modifier for configuring individual box faces.

### 1. Cuboid (`@box`)

The primary primitive for block and voxel-style modeling.

- `from (x, y, z)` — origin / minimum bounds point. Example: `from (0, 0, 0)`
- `to (x, y, z)` — maximum bounds point. Example: `to (1, 0.5, 1)`
- `origin (x, y, z)` — pivot point for rotation. Default: geometric center of the box.
- `rotate (rx, ry, rz)` — rotation in degrees around X, Y, Z axes (or a quaternion of 4 floats).
- `texture "texture_id"` — default texture applied to all faces of the box.
- `shading on|off` — enable or disable lighting/shading on the primitive (default: `on`).
- `delete (face1, face2)` — remove unneeded faces for optimization (`top`, `bottom`, `east`, `west`, `north`, `south`).

#### Face Customization (`@part`)

Inside a `@box` element, you can configure individual faces:

```
@box from (0, 0, 0) to (1, 1, 1) {
    @part tags (top) texture "blocks:oak_planks_top"
    @part tags (north, south, east, west) texture "blocks:oak_planks_side"
}
```

- `tags (faces...)` — faces to configure: `top`, `bottom`, `north`, `south`, `east`, `west`.
- `texture "texture_id"` — texture for the specified faces.
- `region (u1, v1, u2, v2)` — UV coordinates on the texture.
- `region-scale (sx, sy)` — multiplier vector for UV mapping.

---

### 2. Parallelogram (`@rect`)

A flat planar face defined by an origin point and two direction vectors.

- `from (x, y, z)` — starting point of the quad.
- `right (x, y, z)` — direction and width vector along X.
- `up (x, y, z)` — direction and height vector along Y.
- `texture "texture_id"` — texture (default: `$0`).
- `region (u1, v1, u2, v2)` — normalized UV coordinates.
- `flip h|v` — flip UV coordinates horizontally (`h`) or vertically (`v`).
- `shading on|off` — shading flag.
- `normal (nx, ny, nz)` — override normal vector.
- `cull-face front|back|off` — face culling mode.

---

### 3. Triangle (`@tri`)

Basic polygon for angled and complex custom surfaces.

- `a (x, y, z)` — first vertex position.
- `b (x, y, z)` — second vertex position.
- `c (x, y, z)` — third vertex position.
- `uv (u1, v1, u2, v2, u3, v3)` — 6 texture coordinate floats (2 per vertex).
- `texture "texture_id"` — texture.
- `normal (nx, ny, nz)` — normal vector.
- `shading on|off` — shading flag.
- `cull-face front|back|off` — face culling mode.

---

## Skeleton and Bone Hierarchy (`@bone`)

The `.model` format allows defining skeletal hierarchies for animatable characters and entities:

```
@bone name 'body' {
    @box from (-0.2, 0, -0.125) to (0.2, 0.5, 0.15)
    
    @bone name 'head' move (0, 0.5, 0) {
        @box from (-0.2, 0, -0.2) to (0.2, 0.4, 0.2)
    }

    @bone name 'arm_left' move (-0.3, 0.5, 0) {
        @box from (-0.1, -0.4, -0.1) to (0.1, 0, 0.1)
    }
}
```

### Bone Properties:
- `name 'bone_name'` — bone identifier. If omitted, the bone acts as an anonymous transformation group that gets baked into geometry during load. If specified, the bone is exported to the entity skeleton.
- `move (x, y, z)` — translation relative to parent bone.
- `rotate (rx, ry, rz)` — rotation (degrees or quaternion).
- `scale (sx, sy, sz)` — scale (applied before translation).

### Working with Skeletons:
- Root bone (`root`) is created automatically.
- Each named bone becomes an asset sub-model named `model_name.bone_name`.
- Entity definitions attach the skeleton using `"skeleton-name": "model_name"`.
- To squash a model with bones into a single static mesh without bones, specify `"squash": true` in `preload.json`.

---

## Examples

### Stairs block model (`models/stairs.model`):
```
@box from (0, 0, 0) to (1, 0.5, 1) delete (top, north)
@box from (0, 0.5, 0) to (1, 1, 0.5) delete (bottom, north)
@rect from (0, 0.5, 0.5) right (1, 0, 0) up (0, 0, 0.5) texture "$2"
@rect from (0, 0, 0) right (1, 0, 0) up (0, 1, 0) texture "$1"
```

### Script API Loading:
```lua
assets.parse_model("model", model_code, "custom_model")
```
