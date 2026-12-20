# Animation Format (.anim)

Declarative text animation format in Zilda Engine. It is used to drive keyframed and procedural animations for skeletal entities, characters, mobs, cameras, and texture switching.

Animation files use the `.anim` extension and reside in the `animations/` folder of a content pack (or can be loaded dynamically via scripts).

---

## Architecture & Concept

An animation file contains a series of independent directives. Directive order does not matter: each directive drives a specific transformation channel over time.

Targets:
1. **Skeletal Bones**: Specify the bone name via the `bone` attribute:
   ```
   @move bone hand by y ...
   ```
2. **Camera**: Directives without a `bone` attribute target camera channels (such as zoom or position):
   ```
   @zoom by zoom ...
   ```

The channel is selected using `by`:
- Translation: `x`, `y`, `z`
- Rotation: `x`, `y`, `z` (Euler angle order configured by `rotation-order`)
- Scale: `x`, `y`, `z`

Channels can be controlled in two ways:
1. **Keyframe curves (`curve`)**: Interpolated values over discrete keyframes.
2. **Procedural expressions (`func`)**: Continuous mathematical formulas based on time $t$.

---

## Core Directives

- `@move` — Translation along an axis.
- `@rotate` — Rotation around an axis (degrees).
- `@scale` — Scaling factor along an axis.
- `@zoom` — Camera zoom factor.
- `@texture` — Dynamic texture switching (e.g. eye blinking, facial expressions).

---

## Global Configuration (`@configure`)

Place at the beginning of the animation file:

```
@configure fps 60 frames 60 rotation-order XYZ
```

- `fps` — Frame rate (default: 60). Used to calculate time intervals.
- `frames` — Total animation length in frames.
- `duration` — Duration in seconds (alternative to `frames`).
- `rotation-order` — Euler angle rotation evaluation order (`XYZ`, `ZYX`, etc.).

---

## Keyframe Curves (`curve`)

Keyframes are listed inside `{ ... }` blocks with `@key` directives.

Curve interpolation modes:
- `linear` — Linear interpolation between keyframes.
- `const` — Constant step (snaps instantly at keyframe).
- `bezier` — Cubic Bezier curve with control tangents `lx`, `ly`, `rx`, `ry`.

### Example:
```
@rotate bone arm_right by x curve linear {
    @key frame 0 value 0
    @key frame 15 value -45
    @key frame 30 value 0
}
```

### Looping specific channels (`period`):
```
@move bone body by y curve linear period 20 {
    @key frame 0 value 0
    @key frame 10 value 0.2
    @key frame 20 value 0
}
```

---

## Procedural Math Expressions (`func`)

Drive channels continuously using formulas of time `t`:

```
@move bone head by y func (sin(t * 4) * 0.05)
```

Available operators: `+`, `-`, `*`, `/`, `%`, `^`.
Constants: `pi`, `e`.
Functions: `sin`, `cos`, `tan`, `deg`, `rad`, `noise`, `noise2d`, `floor`, `ceil`, `round`, `sign`, `min`, `max`, `sqrt`, `exp`, `log`, `log10`, `rand`.

---

## Script Loading

In Lua scripts:
```lua
assets.parse_animation("anim", anim_source, "walk")
```
