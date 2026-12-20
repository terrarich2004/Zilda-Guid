# Библиотека *shader* (`gfx.shader`)

Библиотека `shader` (также доступна как `gfx.shader`) предоставляет полноценное управление шейдерами OpenGL из скриптов Lua: активацию, проверку наличия, безопасную передачу uniform-параметров любых типов, горячую перекомпиляцию с дефайнами, создание шейдеров из строк на лету, а также объектно-ориентированную обертку `Shader`.

---

## Содержание
- [Обзор единого формата .shd / .shader](#обзор-единого-формата-shd--shader)
- [Режимы рендеринга (директива #render_mode)](#режимы-рендеринга-директива-render_mode)
- [Предзагрузка в preload.json](#предзагрузка-в-preloadjson)
- [Функции библиотеки shader](#функции-библиотеки-shader)
- [Объектный интерфейс Shader](#объектный-интерфейс-shader)
- [Типизированные сеттеры uniform](#типизированные-сеттеры-uniform)
- [Примеры использования](#примеры-использования)

---

## Обзор единого формата .shd / .shader

Движок поддерживает компактный формат объединения вершинного и фрагментного шейдеров в одном файле `.shd` или `.shader`. Файлы размещаются в папке `shaders/` вашего контент-пака (например, `packs/mypack/shaders/water.shd`).

### Поддерживаемые секции и синтаксис
- `#render_mode <параметры>` или `[render_mode] <параметры>` — настройка состояний OpenGL (блендинг, тест глубины, куллинг).
- `#shared` или `[shared]` — общий код (структуры, переменные `varying`, общие функции), который автоматически вставляется в начало вершинного и фрагментного шейдеров.
- `#vertex` или `[vertex]` или `#type vertex` — код вершинного шейдера.
- `#fragment` или `[fragment]` или `#type fragment` — код фрагментного шейдера.

> [!TIP]
> Парсер автоматически генерирует директивы `#line <номер_строки>` для каждой секции, благодаря чему сообщения об ошибках компилятора OpenGL ссылаются в точности на реальные строки исходного `.shd` файла!

### Пример файла water.shd
```glsl
#render_mode blend_alpha, depth_test_on, depth_write_off, no_cull

#shared
layout (std140) uniform Camera {
    mat4 u_projview;
    vec3 u_cam_pos;
};
uniform float u_time;
varying vec2 v_uv;

#vertex
layout (location = 0) in vec3 a_pos;
layout (location = 1) in vec2 a_uv;

void main() {
    v_uv = a_uv;
    vec3 pos = a_pos;
    pos.y += sin(pos.x * 2.0 + u_time * 3.0) * 0.05;
    gl_Position = u_projview * vec4(pos, 1.0);
}

#fragment
uniform vec4 u_water_color;
out vec4 f_color;

void main() {
    f_color = u_water_color;
}
```

---

## Режимы рендеринга (директива #render_mode)

Директива `#render_mode` задает параметры конвейера OpenGL, которые применяются автоматически при активации шейдера (`shader.use()` / `s:use()`) и восстанавливаются в значения по умолчанию при снятии шейдера (`shader.unbind()` / `s:unbind()`):

| Параметр | Описание |
|---|---|
| `blend_none` | Отключение смешивания цветов (по умолчанию). |
| `blend_alpha` | Стандартный альфа-блендинг (`GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA`). |
| `blend_add` | Аддитивное смешивание для эффектов свечения, огня, магии (`GL_SRC_ALPHA, GL_ONE`). |
| `blend_multiply` | Умножение цветов (`GL_DST_COLOR, GL_ZERO`). |
| `blend_screen` | Осветление экрана (`GL_ONE, GL_ONE_MINUS_SRC_COLOR`). |
| `depth_test_on` | Включение теста глубины (по умолчанию). |
| `depth_test_off` | Отключение теста глубины (рендеринг поверх всего мира и геометрии). |
| `depth_write_on` | Включение записи в буфер глубины (по умолчанию). |
| `depth_write_off` | Отключение записи в буфер глубины (для полупрозрачных эффектов, воды, частиц). |
| `cull_none` / `no_cull` | Отключение отсечения нелицевых граней (двусторонний рендеринг). |
| `cull_back` / `back_cull` | Отсечение задних граней (по умолчанию). |
| `cull_front` / `front_cull` | Отсечение передних граней. |
| `depth_func_less` | Тест глубины проходит, если глубина фрагмента строго меньше существующей (`<`). |
| `depth_func_lequal` | Тест глубины проходит, если глубина фрагмента меньше или равна (`<=`, по умолчанию). |
| `depth_func_always` | Тест глубины всегда успешен. |

---

## Предзагрузка в preload.json

Шейдеры контент-пака объявляются в секции `"shaders"` файла `preload.json`:

```json
{
    "shaders": [
        "mypack:water",
        "mypack:fire_shield"
    ]
}
```
Движок последовательно проверяет наличие:
1. `packs/mypack/shaders/water.shd`
2. `packs/mypack/shaders/water.shader`
3. Пары файлов `.glslv` и `.glslf` (устаревший раздельный формат)

Загруженный шейдер регистрируется в ассетах под полным виртуальным именем `mypack:water` (а также автоматически горячо перезагружается при правке файла на диске).

---

## Функции библиотеки shader

### Активация и состояние

```lua
-- Активирует шейдер по имени и применяет его RenderState
shader.use(name: string)

-- Деактивирует текущий активный шейдер и сбрасывает RenderState к дефолтному
shader.unbind()

-- Проверяет, зарегистрирован ли шейдер в ассетах
shader.exists(name: string) -> boolean

-- Проверяет, активен ли в данный момент указанный шейдер (или вообще какой-либо шейдер, если имя опущено)
shader.is_active([name: string]) -> boolean

-- Проверяет наличие uniform-переменной в шейдере
shader.has_uniform(name: string, uniform_name: string) -> boolean
```

### Получение объекта шейдера

```lua
-- Возвращает объект usertype Shader. Вызывает ошибку, если шейдер не найден.
shader.get(name: string) -> Shader
```

### Передача uniform-значений

Функция `shader.set` автоматически определяет тип переданного значения:

```lua
-- Установка uniform в текущий активный шейдер:
shader.set(uniform_name: string, value: any)

-- Установка uniform в конкретный шейдер (автоматически биндит его при необходимости):
shader.set(shader_name: string, uniform_name: string, value: any)

-- Пакетная установка uniform через ассоциативную таблицу:
shader.set(shader_name: string, {
    u_time = 2.5,
    u_color = { 1.0, 0.5, 0.2, 1.0 },
    u_speed = 10
})
```

#### Поддерживаемые типы значений:
- `boolean` — передается как целое число (`0` или `1`) в `uniform1i`.
- `number` — передается как float в `uniform1f` (или integer, если передан в `uniform_int`).
- `vec2` / `{x, y}` — передается в `uniform2f`.
- `vec3` / `{x, y, z}` — передается в `uniform3f`.
- `vec4` / `{x, y, z, w}` — передается в `uniform4f`.
- `mat4` / таблица из 16 чисел — передается в `uniformMatrix4fv`.
- Массив чисел `table<number>` — передается как float-массив в `uniform1fv`.

### Перекомпиляция и динамическая компиляция

```lua
-- Горячая перекомпиляция шейдера с добавлением макросов предпроцессора (#define)
shader.recompile(name: string, [defines: table<string>])

-- Пример:
shader.recompile("mypack:water", { "ENABLE_FOAM", "HIGH_QUALITY_WATER" })

-- Компиляция нового шейдера из строки исходного кода .shd на лету
local s = shader.load("dynamic_blur", [[
#render_mode blend_none
#vertex
layout (location = 0) in vec2 a_pos;
void main() { gl_Position = vec4(a_pos, 0.0, 1.0); }
#fragment
out vec4 color;
void main() { color = vec4(1.0, 0.0, 0.0, 1.0); }
]])
```

---

## Объектный интерфейс Shader

Методы объекта `Shader`, возвращаемого вызовом `shader.get(name)` или `shader.load(...)`:

```lua
local s = shader.get("mypack:water")

-- Активирует данный шейдер и его параметры рендера
s:use()

-- Снимает бинд шейдера
s:unbind()

-- Проверяет, активен ли сейчас данный шейдер
if s:is_active() then ... end

-- Возвращает имя шейдера
print(s:name()) -- "mypack:water"

-- Проверяет наличие uniform-переменной
if s:has("u_time") then ... end

-- Устанавливает uniform-значение
s:set("u_time", 12.34)
s:set("u_color", { 0.1, 0.5, 0.9, 0.8 })

-- Перекомпилирует шейдер с макроопределениями
s:recompile({ "FOG_ENABLED" })

-- Возвращает текстовое описание настроенного режима рендера
print(s:render_mode()) 
-- Вывод: "blend_alpha, depth_test_on, depth_write_off, no_cull"

-- Отрисовка 2D-квада (полный экран или окно заданных координат):
-- 1) Без аргументов: полноэкранный квад (-1..1)
s:draw_quad()
-- 2) Пиксельные координаты: (x, y, w, h, screen_w, screen_h)
s:draw_quad(20, 20, 240, 240, screen_w, screen_h)
-- 3) Нормализованные координаты OpenGL (-1..1): (x1, y1, x2, y2)
s:draw_quad(-0.5, -0.5, 0.5, 0.5)

-- Метод __tostring
print(s) -- "Shader(mypack:water)"
```

---

## Типизированные сеттеры uniform

Если требуется гарантировать конкретный тип данных OpenGL без автоматического определения, доступны вспомогательные функции:

```lua
shader.uniform_int(shader_name: string, uniform: string, value: number)
shader.uniform_float(shader_name: string, uniform: string, value: number)
shader.uniform_vec2(shader_name: string, uniform: string, x: number, y: number)
shader.uniform_vec3(shader_name: string, uniform: string, x: number, y: number, z: number)
shader.uniform_vec4(shader_name: string, uniform: string, x: number, y: number, z: number, w: number)
shader.uniform_mat4(shader_name: string, uniform: string, matrix: mat4 | table)
```

---

## Примеры использования

### Пример 1: Использование пользовательского шейдера в хуке HUD

```lua
-- scripts/hud.lua
local water_shader = nil

function on_hud_open()
    if shader.exists("mypack:water") then
        water_shader = shader.get("mypack:water")
    end
end

function on_hud_render(delta_time)
    if not water_shader then return end

    water_shader:use()
    water_shader:set("u_time", time.uptime())
    water_shader:set("u_water_color", { 0.2, 0.6, 0.9, 0.85 })

    -- Рендеринг геометрии...
    
    water_shader:unbind()
end
```

### Пример 2: Переключение качества графики на лету

```lua
function set_shader_quality(high_quality)
    local defines = {}
    if high_quality then
        table.insert(defines, "HIGH_QUALITY")
        table.insert(defines, "ENABLE_REFLECTIONS")
    end
    
    shader.recompile("mypack:water", defines)
end
```

### Пример 3: Загрузка шейдера из ассетов через `assets.parse_shader`

```lua
local source = file.read("mypack:shaders/custom_post.shd")
local my_shader = assets.parse_shader("shd", source, "custom_post")
my_shader:use()
```
