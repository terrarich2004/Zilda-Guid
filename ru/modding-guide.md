# Моддинг в Zilda Engine

Справочник по созданию контент-паков, воксельных блоков, предметов, сущностей, генераторов мира и скриптов.

Движок Zilda построен на модульной структуре: весь игровой контент (блоки, предметы, сущности, рецепты, генераторы мира и элементы интерфейса) вынесен в отдельные **контент-паки**. Свойства объектов задаются декларативно в файлах JSON и TOML, разметка интерфейса — в XML, а вся логика взаимодействия и механики пишется на **Luau** (с поддержкой статической типизации, JIT CodeGen и нативных буферов).

Движок ZildaEngine использует собственную виртуальную файловую систему (VFS), что бы моды не зависели от физических путей на диске, компонентную модель (ECS) для сущностей и встроенную систему процедурной генерации ландшафта.

---

## Содержание

1. [Виртуальная файловая система (VFS)](#1-виртуальная-файловая-система-vfs)
   - 1.1 [Источники контента и приоритеты](#11-источники-контента-и-приоритеты)
   - 1.2 [Пути к файлам и чтение в Lua](#12-пути-к-файлам-и-чтение-в-lua)
2. [Структура контент-пака](#2-структура-контент-пака)
   - 2.1 [Манифест package.json](#21-манифест-packagejson)
   - 2.2 [Файловое дерево](#22-файловое-дерево)
   - 2.3 [Файлы content.json и tags.toml](#23-файлы-contentjson-и-tagstoml)
3. [Блоки (JSON)](#3-блоки-json)
   - 3.1 [Текстуры, модель и освещение](#31-текстуры-модель-и-освещение)
   - 3.2 [Профили вращения (rotation)](#32-профили-вращения-rotation)
   - 3.3 [Многоблочные структуры (size, сегменты)](#33-многоблочные-структуры-size-сегменты)
   - 3.4 [Коллизии, хитбоксы и опора](#34-коллизии-хитбоксы-и-опора)
   - 3.5 [Варианты состояний (state-based)](#35-варианты-состояний-state-based)
   - 3.6 [Поля данных вокселя (fields)](#36-поля-данных-вокселя-fields)
   - 3.7 [Материалы звуков (block_materials)](#37-материалы-звуков-block_materials)
4. [Предметы (JSON)](#4-предметы-json)
   - 4.1 [Свойства предметов](#41-свойства-предметов)
   - 4.2 [Локальные свойства предметов в слотах (inventory.set_data)](#42-локальные-свойства-предметов-в-слотах-inventoryset_data)
5. [Сущности и компоненты (ECS)](#5-сущности-и-компоненты-ecs)
   - 5.1 [Декларация сущности (JSON)](#51-декларация-сущности-json)
   - 5.2 [Встроенные компоненты (transform, rigidbody, health)](#52-встроенные-компоненты-transform-rigidbody-health)
   - 5.3 [Пользовательские компоненты](#53-пользовательские-компоненты)
   - 5.4 [Спавн и контроль сущностей в Lua](#54-спавн-и-контроль-сущностей-в-lua)
6. [Поиск пути для мобов (Pathfinding)](#6-поиск-пути-для-мобов-pathfinding)
7. [Генерация мира](#7-генерация-мира)
   - 7.1 [Конфигурация генератора](#71-конфигурация-генератора)
   - 7.2 [Карты высот (Heightmap)](#72-карты-высот-heightmap)
   - 7.3 [Структуры и воксельные фрагменты](#73-структуры-и-воксельные-фрагменты)
8. [Скриптинг на Luau](#8-скриптинг-на-luau)
   - 8.1 [Окружение, local и кэширование ID](#81-окружение-local-и-кэширование-id)
   - 8.2 [События блоков (scripts/имя_блока.lua)](#82-события-блоков-scriptsимя_блокаlua)
   - 8.3 [События предметов (scripts/имя_предмета.lua)](#83-события-предметов-scriptsимя_предметаlua)
   - 8.4 [Скрипты мира (scripts/world.lua)](#84-скрипты-мира-scriptsworldlua)
   - 8.5 [Клиентский оверлей и ввод (scripts/hud.lua)](#85-клиентский-оверлей-и-ввод-scriptshudlua)
   - 8.6 [Шина событий (events)](#86-шина-событий-events)
   - 8.7 [Справочник основных функций API](#87-справочник-основных-функций-api)
9. [Сетевое взаимодействие (Network)](#9-сетевое-взаимодействие-network)
10. [Пользовательский интерфейс (XML UI)](#10-пользовательский-интерфейс-xml-ui)
    - 10.1 [Элементы разметки](#101-элементы-разметки)
    - 10.2 [Обработка событий и объект document](#102-обработка-событий-и-объект-document)
11. [Локализация (texts/)](#11-локализация-texts)
12. [Погода, эффекты и 3D-текст](#12-погода-эффекты-и-3d-текст)
13. [Примеры реализации](#13-примеры-реализации)
    - 13.1 [Пример 1: Блок с переключением по ПКМ (лампа)](#131-пример-1-блок-с-переключением-по-пкм-лампа)
    - 13.2 [Пример 2: Механизм с периодическим тиком (генератор)](#132-пример-2-механизм-с-периодическим-тиком-генератор)
    - 13.3 [Пример 3: Инструмент с расходом прочности](#133-пример-3-инструмент-с-расходом-прочности)
    - 13.4 [Пример 4: Сущность с поведением (компонент моба)](#134-пример-4-сущность-с-поведением-компонент-моба)
14. [Тестирование и отладка](#14-тестирование-и-отладка)

---

## 1. Виртуальная файловая система (VFS)

Доступ к файлам внутри движка Zilda изолирован от реальных путей на жестком диске. При старте игры движок сканирует каталоги и монтирует каждый найденный пакет в общее виртуальное дерево. Идентификатор пакета (`id`) становится префиксом для доступа ко всем его ресурсам.

### 1.1 Источники контента и приоритеты

Поиск пакетов ведётся по четырём каталогам. При совпадении ID пакета используется версия из источника с более высоким приоритетом:

| Точка входа | Физический каталог | Назначение |
| :--- | :--- | :--- |
| `world:content` | `<папка_мира>/content/` | **Наивысший приоритет.** Пакеты, привязанные к конкретному сохранению. Это гарантирует, что порядок числовых индексов блоков не собьётся при переносе сохранения. |
| `user:content` | `~/.zilda/content/` (или `%APPDATA%`) | Пользовательские пакеты, доступные во всех мирах на компьютере игрока. |
| `project:content` | `<каталог_проекта>/content/` | Пакеты текущего разрабатываемого проекта при запуске с флагом `--project`. |
| `res:content` | `res/content/` | Базовый системный контент дистрибутива движка (включая системный пакет `base`). |

### 1.2 Пути к файлам и чтение в Lua

Пути к файлам записываются в формате `<packid>:<путь_внутри_пака>`. По умолчанию точки доступа открываются только на **чтение**:

```lua
-- Чтение файла конфигурации
local text = file.read("my_mod:config/settings.json")
local cfg = json.parse(text)

-- Проверка наличия файла
if file.exists("my_mod:textures/blocks/stone.png") then
    print("Текстура найдена")
end
```

---

## 2. Структура контент-пака

### 2.1 Манифест package.json

В корне каждого мода находится файл `package.json`:

```json
{
  "id": "crystal_craft",
  "title": "Crystal Craft",
  "version": "1.0.0",
  "creator": "Modder",
  "description": "Энергетические кристаллы и инструменты.",
  "dependencies": [
    "!base@>=1.0.0",
    "?sound_pack@>=0.5",
    "~decorations"
  ]
}
```

**Правила для `id`:** латинские буквы, цифры и символ подчёркивания `_` (длина от 2 до 24 символов, не может начинаться с цифры).

**Префиксы в `dependencies`:**
- `!` (по умолчанию) — обязательная зависимость. Без неё игра завершится с ошибкой.
- `?` — опциональная зависимость. Если пакет найден, он инициализируется раньше текущего.
- `~` — слабая зависимость для порядка сортировки.
- `@>=1.0.0` — ограничение версии SemVer.

### 2.2 Файловое дерево

```text
crystal_craft/
 ├── package.json              # Манифест пакета
 ├── icon.png                  # Иконка мода (128x128 PNG)
 ├── blocks/                   # Описания воксельных блоков (.json)
 ├── items/                    # Описания предметов и инструментов (.json)
 ├── block_materials/          # Звуки шагов, удара и поломки вокселей (.json)
 ├── entities/                 # Описания сущностей (мобы, снаряды, лут)
 ├── skeletons/                # Иерархии костей моделей (.json)
 ├── scripts/                  # Скрипты логики
 │    ├── components/          # ECS-компоненты сущностей
 │    ├── world.lua            # События жизненного цикла мира
 │    └── hud.lua              # Клиентский интерфейс и горячие клавиши
 ├── modules/                  # Общие модули для require
 ├── layouts/                  # XML разметка окон и скрипты .xml.lua
 ├── generators/               # Конфигурации генераторов мира
 ├── textures/                 # Текстуры (blocks/ и items/)
 ├── models/                   # 3D модели вокселей (.model, .mdl, .vec3, .obj)
 ├── texts/                    # Словари перевода (ru_RU.txt, en_US.txt)
 └── tests/                    # Файлы автоматических тестов
```

### 2.3 Файлы content.json и tags.toml

- `content.json` — автоматически формируется движком при создании мира. В нём фиксируются соответствия между строковыми именами и числовыми ID в воксельной сетке. Редактировать вручную не требуется.
- `tags.toml` — файл добавления тегов. Позволяет привязать тег к блокам из других пакетов без изменения их исходных файлов:

```toml
# tags.toml
"crystal_craft:conductor" = [
    "base:copper_block",
    "crystal_craft:energy_conduit"
]
```

---

## 3. Блоки (JSON)

Каждый блок описывается в файле `blocks/<имя_блока>.json`.

### 3.1 Текстуры, модель и освещение

```json
{
  "texture-faces": [
    "crystal_side",   // 1: Запад  (X-)
    "crystal_side",   // 2: Восток (X+)
    "crystal_bottom", // 3: Низ    (Y-)
    "crystal_top",    // 4: Верх   (Y+)
    "crystal_side",   // 5: Юг     (Z-)
    "crystal_side"    // 6: Север  (Z+)
  ],
  "model": "block",
  "emission": [14, 2, 12],
  "light-passing": true,
  "translucent": true,
  "draw-group": 1,
  "obstacle": true,
  "hitbox": [0.0, 0.0, 0.0, 1.0, 1.0, 1.0],
  "base:durability": 2.0,
  "base:loot": [
    { "item": "crystal_craft:crystal_shard", "min": 1, "max": 3, "chance": 1.0 }
  ],
  "script-name": "power_crystal",
  "tick-interval": 20
}
```

| Свойство | Тип | Назначение |
| :--- | :--- | :--- |
| `texture-faces` | array[6] | Текстуры для 6 сторон вокселя в порядке: `[-X, +X, -Y, +Y, -Z, +Z]`. Имена берутся из `textures/blocks/` без суффикса `.png`. |
| `texture` | string | Одна текстура на все стороны блока (взаимоисключающее с `texture-faces`). |
| `model` | string | Тип геометрии: `"block"` (куб), `"aabb"` (по форме хитбокса), `"X"` (трава), `"none"` (невидимый), `"custom"` (3D-модель). |
| `model-name` | string | Имя 3D-модели из папки `models/` (нужно при `"model": "custom"`). |
| `emission` | [R, G, B] | Свечение блока от 0 до 15 по каналам. Например, `[15, 12, 4]` даёт жёлтый свет. |
| `light-passing` | boolean | Пропускает ли блок искусственный свет (true для стекла, листвы). |
| `translucent` | boolean | Включает альфа-смешивание текстуры (вода, лёд, цветное стекло). |
| `script-name` | string | Имя файла скрипта в папке `scripts/` (без расширения `.lua`). |
| `tick-interval` | integer | Интервал вызова `on_block_tick` в игровых тактах (20 тактов = 1 секунда). |

### 3.2 Профили вращения (rotation)

Свойство `"rotation"` задаёт, как ориентируется блок при установке:

| Профиль | Ориентация | Применение |
| :--- | :--- | :--- |
| `"none"` | Блок не вращается (по умолчанию). | Камень, земля, песок. |
| `"pipe"` | Ориентация вдоль нормали грани клика (6 направлений). | Брёвна, трубы, лампы. |
| `"pane"` | Ориентация по взгляду игрока (4 стороны света). | Печи, сундуки, двери, таблички. |
| `"stairs"` | 4 стороны света + перевёрнутые положения. | Ступени, крыши. |
| `"ladder"` | На стенах как труба, на полу как панель. | Настенные лестницы. |

### 3.3 Многоблочные структуры (size, сегменты)

Блок может занимать более одной ячейки сетки через свойство `"size": [X, Y, Z]`:

```json
{
  "model": "custom",
  "model-name": "big_workbench",
  "size": [2, 1, 1],                 // Блок размером 2 метра в ширину и 1 в высоту
  "grounding-behaviour": "origin",   // "origin" - опора только под главным блоком, "complete" - под всеми
  "grounded": true
}
```

В Lua: `block.is_segment(x, y, z)` проверяет, является ли блок зависимым сегментом, а `block.seek_origin(x, y, z)` возвращает координаты основного блока.

### 3.4 Коллизии, хитбоксы и опора

Хитбокс задаётся массивом из 6 чисел: `[min_x, min_y, min_z, size_x, size_y, size_z]` в пределах от 0.0 до 1.0:

```json
"obstacle": true,                           // true - игрок упирается в блок, false - проходит сквозь
"hitbox": [0.0, 0.0, 0.0, 1.0, 0.5, 1.0], // Плита высотой полметра
"grounded": true,                           // Разрушается при сносе блока снизу
"replaceable": false                        // Можно ли поставить другой блок прямо в эту ячейку
```

Для составных хитбоксов используется свойство `hitboxes`:
```json
"hitboxes": [
  [0.0, 0.0, 0.0, 1.0, 0.6, 1.0],
  [0.2, 0.6, 0.2, 0.6, 0.4, 0.6]
]
```

### 3.5 Варианты состояний (state-based)

Переключение состояний блока без регистрации отдельных ID:

```json
{
  "model": "block",
  "texture": "lamp_off",
  "state-based": {
    "offset": 0,
    "bits": 1,
    "variants": [
      {
        "texture": "lamp_on",
        "emission": [15, 15, 12]
      }
    ]
  }
}
```

В Lua: `block.set_variant(x, y, z, 1)` переключает вариант, а `block.get_variant(x, y, z)` читает текущий индекс.

Каждый вариант также может переопределять свойство `hitbox` (или `hitboxes`), что позволяет реализовывать физику слоёв (например, снежные покровы разной высоты в стиле Minecraft Bedrock или открывающиеся люки) в рамках одного ID блока.

### 3.6 Поля данных вокселя (fields)

Хранение произвольных типизированных данных внутри вокселя (до 240 байт суммарно):

```json
"fields": {
  "stored_energy": { "type": "int32" },
  "temperature":   { "type": "float32" },
  "owner_name":    { "type": "char", "length": 32 }
}
```

Запись в Lua: `block.set_field(x, y, z, "stored_energy", 500)`.  
Чтение: `block.get_field(x, y, z, "stored_energy")`.

### 3.7 Материалы звуков (block_materials)

В JSON блока указывается `"material": "crystal_craft:crystal"`. Сам файл `block_materials/crystal.json` связывает звуки:

```json
{
  "steps-sound": "crystal_craft:step_crystal",
  "hit-sound":   "crystal_craft:hit_crystal",
  "break-sound": "crystal_craft:break_crystal"
}
```

---

## 4. Предметы (JSON)

### 4.1 Свойства предметов

Файл `items/ruby_pickaxe.json`:

```json
{
  "icon-type": "sprite",
  "icon": "items:ruby_pickaxe",
  "caption": "Рубиновая кирка",
  "description": "Инструмент для добычи твердых пород.",
  "stack-size": 1,
  "uses": 750,
  "uses-display": "vbar",
  "script-name": "ruby_pickaxe"
}
```

| Свойство | Тип | Назначение |
| :--- | :--- | :--- |
| `icon-type` | string | `"sprite"` (2D текстура из атласа) или `"block"` (3D модель вокселя). |
| `icon` | string | Имя текстуры в формате `"items:имя"` или `"blocks:имя"`. |
| `placing-block` | string | ID блока, устанавливаемого при клике ПКМ по земле. |
| `stack-size` | integer | Максимальный размер стака (по умолчанию 64). |
| `uses` | integer | Прочность предмета. Уменьшается через `inventory.use`. |
| `uses-display` | string | Отображение прочности: `"vbar"` (шкала), `"number"`, `"relation"`, `"none"`. |

### 4.2 Локальные свойства предметов в слотах (inventory.set_data)

В слоты инвентаря можно записывать любые произвольные данные (заточка, уровень, счётчики):

```lua
local invid = player.get_inventory(playerid)
local slot = 0

-- Запись локальных данных:
inventory.set_data(invid, slot, "level", 3)
inventory.set_data(invid, slot, "kills", 42)

-- Чтение:
local lvl = inventory.get_data(invid, slot, "level") or 0
inventory.set_description(invid, slot, string.format("Уровень: +%d | Убийств: %d", lvl, 42))
```

---

## 5. Сущности и компоненты (ECS)

### 5.1 Декларация сущности (JSON)

Файл `entities/golem.json` объединяет скелет, хитбокс и список компонентов:

```json
{
  "skeleton": "crystal_craft:golem",
  "hitbox": [0.8, 2.0, 0.8],
  "components": [
    "base:rigidbody",
    "base:health",
    "crystal_craft:golem_ai"
  ]
}
```

### 5.2 Встроенные компоненты (transform, rigidbody, health)

| Компонент | Основные методы | Назначение |
| :--- | :--- | :--- |
| `transform` | `get_pos()`, `set_pos(vec3)`, `get_rot()`, `set_rot(mat4)` | Позиция, масштаб и матрица вращения сущности в мире. |
| `rigidbody` | `get_vel()`, `set_vel(vec3)`, `set_gravity_scale(float)`, `set_linear_damping(float)` | Физическое тело: линейная скорость, гравитация, трение и коллизии с вокселями. |
| `health` | `get_health()`, `damage(amount)`, `heal(amount)` | Здоровье сущности и обработка входящего урона. |

### 5.3 Пользовательские компоненты

Компонент создаётся в `scripts/components/golem_ai.lua`:

```lua
-- Вызывается при спавне
function on_spawn()
    print("Сущность создана: " .. entity:get_uid())
end

-- Физический такт (20 раз в сек)
function on_update(tps)
    local pos = entity.transform:get_pos()
    -- логика поведения
end

-- Обработка урона
function on_hit(damage, attacker_uid)
    print("Получен урон: " .. damage)
end

-- Вызывается перед удалением
function on_despawn()
    print("Сущность удалена")
end
```

### 5.4 Спавн и контроль сущностей в Lua

```lua
-- Спавн сущности по координатам:
local uid = entities.spawn("crystal_craft:golem", {100.5, 65.0, -40.5})

-- Получение компонента и управление скоростью:
local body = entities.get_component(uid, "base:rigidbody")
if body then
    body:set_vel({0, 5.0, 0}) -- импульс вверх
end
```

---

## 6. Поиск пути для мобов (Pathfinding)

Библиотека `pathfinding` строит маршрут по воксельной сетке:

```lua
local from = entity.transform:get_pos()
local to = player.get_pos(playerid)

local path = pathfinding.find_path(from, to, {
    jump_height = 1,     -- высота прыжка в блоках
    max_drop = 3,        -- допустимая высота спрыгивания
    allow_water = false, -- избегать воду
    max_distance = 48    -- максимальная дальность поиска
})

if path and #path > 0 then
    local next_point = path[1]
    -- движение в сторону next_point
end
```

---

## 7. Генерация мира

### 7.1 Конфигурация генератора

Генератор объявляется в `generators/crystal_world.toml`, а файлы биомов и структур размещаются в папке `generators/crystal_world.files/`:

```toml
caption = "Кристальный мир"
biome-parameters = 2
sea-level = 60
heights-bpd = 4
player-min-spawn-height = 62
```

### 7.2 Карты высот (Heightmap)

Скрипт `generators/crystal_world.files/script.lua` формирует высоты чанков с помощью шумов:

```lua
function generate_heightmap(x, z, width, height, inputs)
    local map = Heightmap(width, height)
    map:noise(x, z, 0.006, 28.0, 4) -- фрактальный шум Перлина
    map:cellnoise(x, z, 0.02, 8.0)  -- ячеистый шум
    return map
end
```

### 7.3 Структуры и воксельные фрагменты

Структуры объявляются в `structures.toml` и загружаются из файлов воксельных фрагментов:

```toml
[[structure]]
name = "crystal_pillar"
fragment = "crystal_pillar.vox"
chance = 0.02
biomes = ["crystal_plains"]
```

---

## 8. Скриптинг на Luau

### 8.1 Возможности Luau, окружение и кэширование ID

Движок ZildaEngine использует высокопроизводительный встраиваемый язык **Luau 0.742** с JIT-компилятором (CodeGen).

**Особенности Luau для разработчиков модов**:
- **Статическая типизация**: включите строгую проверку типов добавив `--!strict` в первой строке скрипта.
- **Нативные буферы `buffer`**: для прямого быстрого чтения/записи байт без накладных расходов памяти (`buffer.create`, `buffer.readu8`, `buffer.writeu8`, `buffer.copy` и др.).
- **Современный синтаксис**: поддерживаются операторы составного присваивания (`+=`, `-=`, `*=`, `/=`, `%=`), оператор `continue` в циклах и тернарные конструкции (`local val = if cond then a else b`).
- **Сборщик мусора без пауз**: инкрементальный сборщик мусора Luau обеспечивает стабильный фреймрейт без микрофризов.

Каждый контент-пак выполняется в собственном изолированном пространстве имён:
- Всегда объявляйте переменные через `local`, чтобы не засорять глобальную таблицу `_G`.
- Сохраняйте числовые индексы блоков вверху файла: `local STONE_ID = block.index("base:stone")`. Это существенно быстрее повторных строковых поисков в тиках и цикле рендеринга.

### 8.2 События блоков (scripts/имя_блока.lua)

| Колбэк | Когда вызывается |
| :--- | :--- |
| `on_interact(x, y, z, playerid) -> bool` | Клик ПКМ по блоку. Если вернуть `true`, движок **отменяет установку блока из руки игрока**. Обязательно для дверей, сундуков и интерфейсов. |
| `on_placed(x, y, z, playerid)` | Вызывается сразу после установки блока игроком в мир. |
| `on_broken(x, y, z, playerid)` | Вызывается сразу после разрушения вокселя игроком. |
| `on_update(x, y, z)` | Вызывается при изменении любого из 6 соседних вокселей. |
| `on_random_update(x, y, z)` | Случайный такт вокселя (рост растений, таяние льда). |
| `on_block_tick(x, y, z, tps)` | Периодический тик блока. Частота задаётся свойством `tick-interval` (`tps = 20 / tick-interval`). |
| `on_block_present(x, y, z)` | Вызывается при загрузке или создании чанка с этим блоком. |
| `on_block_removed(x, y, z)` | Вызывается при выгрузке чанка. |

### 8.3 События предметов (scripts/имя_предмета.lua)

| Колбэк | Когда вызывается |
| :--- | :--- |
| `on_use(playerid)` | Клик ПКМ в воздух (еда, метание предметов, заклинания). |
| `on_use_on_block(x, y, z, playerid, normal) -> bool` | Клик ПКМ по блоку. Вектор `normal` указывает грань (например, `{0, 1, 0}` — верхняя грань). Возврат `true` отменяет установку блока. |
| `on_block_break_by(x, y, z, playerid) -> bool` | Удар ЛКМ по блоку этим инструментом. Возврат `true` предотвращает разрушение блока. |

### 8.4 Скрипты мира (scripts/world.lua)

```lua
function on_world_open()
    print("Мир загружен")
end

function on_chunk_present(x, z, loaded)
    -- loaded = false, если чанк только что сгенерирован
    -- loaded = true, если чанк считан из файла сохранения
end

function on_world_save()
    -- перед сохранением мира
end
```

### 8.5 Клиентский оверлей и ввод (scripts/hud.lua)

```lua
function on_hud_open(playerid)
    input.add_callback("crystal_craft.toggle", function()
        console.log("Хоткей нажат")
    end)
end

function on_hud_render()
    -- рендер каждый кадр экрана
end
```

### 8.6 Шина событий (events)

```lua
events.on("pack:custom_event", function(arg1, arg2)
    print("Событие получено: " .. tostring(arg1))
end)

events.emit("pack:custom_event", 123, "test")
```

### 8.7 Справочник основных функций API

| Библиотека | Методы и назначение |
| :--- | :--- |
| `block` | `get(x,y,z)` — числовой ID вокселя.<br>`set(x,y,z, id, states, noupdate)` — быстрая установка блока.<br>`place(x,y,z, id, states, playerid)` — установка от лица игрока.<br>`destruct(x,y,z, playerid)` — разрушение с лутом и звуком.<br>`get_variant / set_variant` — чтение и запись варианта блока.<br>`get_field / set_field` — чтение и запись типизированных полей. |
| `inventory` | `get(invid, slot)` — возвращает ID предмета и количество.<br>`set(invid, slot, itemid, count)` — запись в слот.<br>`add(invid, itemid, count)` — добавление в первый свободный слот.<br>`use(invid, slot, count)` — расход прочности.<br>`size(invid)` — размер инвентаря в слотах. |
| `player` | `get_pos(pid)`, `set_pos(pid, x,y,z)` — координаты игрока.<br>`get_inventory(pid)` — ID инвентаря игрока. |
| `audio` | `play_sound(name, x,y,z, volume, pitch)` — 3D звук в координатах.<br>`play_music(name)` — фоновая музыка. |
| `gfx.particles` | `emit(origin, count, preset)` — запуск эмиттера частиц. |
| `console` | `add_command(cmd, desc, handler, is_cheat)` — регистрация консольной команды. |

---

## 9. Сетевое взаимодействие (Network)

Библиотека `network` позволяет выполнять сетевые HTTP-запросы и открывать TCP/UDP сокеты:

```lua
-- Асинхронный HTTP GET запрос
network.get("https://api.example.com/status", function(response)
    print("Ответ сервера: " .. response)
end)

-- Открытие TCP-сервера
local server = network.tcp_open(25565, function(client)
    print("Клиент подключен: " .. client:get_address())
    client:send("HELO\n")
end)
```

---

## 10. Пользовательский интерфейс (XML UI)

### 10.1 Элементы разметки

Файл `layouts/station.xml`:

```xml
<panel size="360, 240" color="#161b22EE" gravity="center-center">
  <label pos="20, 16" text="Преобразователь" color="#FFFFFF" />
  <slot pos="50, 70" size="48, 48" index="0" />
  <button id="start_btn" pos="140, 75" size="80, 38" text="Пуск" onclick="on_start_click" />
  <slot pos="250, 70" size="48, 48" index="1" />
  <label id="status_lbl" pos="50, 160" text="Ожидание..." color="#9aa0a7" />
</panel>
```

| Тег | Атрибуты | Описание |
| :--- | :--- | :--- |
| `<panel>` | `size, pos, color, orientation, scrollable` | Панель-контейнер для других элементов. |
| `<button>` | `text, onclick, hover-color, pressed-color` | Кнопка. |
| `<label>` | `text, color` | Текстовая надпись. |
| `<slot>` | `index, size, pos` | Интерактивный слот инвентаря. |
| `<textbox>` | `text, placeholder, multiline, syntax="lua"` | Поле ввода с кареткой и подсветкой синтаксиса. |
| `<trackbar>` | `min, max, step, val` | Ползунок числовых значений. |
| `<checkbox>` | `checked, text` | Флажок переключателя. |
| `<image>` | `src, size` | Изображение или иконка. |
| `<splitbox>` | `split-pos` | Контейнер с подвижным разделителем. |

### 10.2 Обработка событий и объект document

Файл `layouts/station.xml.lua`:

```lua
function on_open(invid, x, y, z)
    document["status_lbl"].text = "Готов к работе"
end

function on_start_click()
    document["status_lbl"].text = "Процесс запущен"
    document["start_btn"].enabled = false
    audio.play_sound("crystal_craft:click", 0, 0, 0, 1.0, 1.0)
end
```

---

## 11. Локализация (texts/)

Словари хранятся в `texts/ru_RU.txt` и `texts/en_US.txt`:

```text
# texts/ru_RU.txt
crystal_craft:item.ruby_pickaxe = Рубиновая кирка
crystal_craft:ui.start = Запустить
```

В JSON и XML используйте префикс `@`: `"caption": "@crystal_craft:item.ruby_pickaxe"`.

---

## 12. Погода, эффекты и 3D-текст

```lua
-- Управление дождём и туманом
gfx.weather.set_rain(0.5)
gfx.weather.set_fog(0.3)

-- Включение шейдерного пост-эффекта
gfx.posteffects.set("bloom", true)

-- 3D табличка или индикатор над блоком
gfx.text3d.add({x + 0.5, y + 1.2, z + 0.5}, "Кристалл #1", {
    color = {255, 255, 255, 255},
    scale = 0.5,
    billboard = true
})
```

---

## 13. Примеры реализации

### 13.1 Пример 1: Блок с переключением по ПКМ (лампа)

Клик ПКМ меняет вариант блока (0 или 1), воспроизводит звук и возвращает true для отмены установки блока из руки.

```lua
-- scripts/crystal_lamp.lua
function on_interact(x, y, z, playerid)
    local cur = block.get_variant(x, y, z)
    local nxt = (cur == 0) and 1 or 0
    block.set_variant(x, y, z, nxt)
    audio.play_sound("crystal_craft:switch_click", x + 0.5, y + 0.5, z + 0.5, 1.0, 1.0)
    return true
end
```

### 13.2 Пример 2: Механизм с периодическим тиком (генератор)

Блок тикает раз в секунду, накапливает значение в поле stored_energy и передаёт излишек соседнему блоку.

```lua
-- scripts/generator.lua
local DIRS = {{1,0,0}, {-1,0,0}, {0,0,1}, {0,0,-1}}

function on_placed(x, y, z, playerid)
    block.set_field(x, y, z, "stored_energy", 0)
end

function on_block_tick(x, y, z, tps)
    local nrg = (block.get_field(x, y, z, "stored_energy") or 0) + 5
    block.set_field(x, y, z, "stored_energy", math.min(500, nrg))

    if nrg >= 10 then
        for _, d in ipairs(DIRS) do
            local neighbor_nrg = block.get_field(x + d[1], y + d[2], z + d[3], "stored_energy")
            if neighbor_nrg and neighbor_nrg < 500 then
                block.set_field(x + d[1], y + d[2], z + d[3], "stored_energy", neighbor_nrg + 10)
                block.set_field(x, y, z, "stored_energy", nrg - 10)
                break
            end
        end
    end
end
```

### 13.3 Пример 3: Инструмент с расходом прочности

Клик ПКМ предметом по вокселю ставит факел на поверхности грани, воспроизводит звук и тратит 1 прочность.

```lua
-- scripts/wand.lua
local TORCH_ID = block.index("base:torch")

function on_use_on_block(x, y, z, playerid, normal)
    local tx = x + normal[1]
    local ty = y + normal[2]
    local tz = z + normal[3]

    if block.is_replaceable_at(tx, ty, tz) then
        block.place(tx, ty, tz, TORCH_ID, 0, playerid)
        audio.play_sound("crystal_craft:wand_cast", tx, ty, tz, 1.0, 1.0)
        
        local invid = player.get_inventory(playerid)
        inventory.use(invid, 0, 1) -- уменьшаем uses слота в руке на 1
        return true
    end
    return false
end
```

### 13.4 Пример 4: Сущность с поведением (компонент моба)

Каждый тик компонент проверяет дистанцию до игрока и при сближении задаёт линейную скорость.

```lua
-- scripts/components/mob_ai.lua
function on_update(tps)
    local my_pos = entity.transform:get_pos()
    local target_pos = player.get_pos(0)

    local dx = target_pos[1] - my_pos[1]
    local dz = target_pos[3] - my_pos[3]
    local dist = math.sqrt(dx * dx + dz * dz)

    if dist < 16.0 and dist > 1.5 then
        local speed = 3.0
        local vy = entity.rigidbody:get_vel()[2]
        entity.rigidbody:set_vel({ (dx / dist) * speed, vy, (dz / dist) * speed })
    end
end
```

---

## 14. Тестирование и отладка

Для запуска тестов без создания окна GLFW и видеоконтекста используются флаги `--headless` и `--test`:

```bash
./zilda.exe --headless --test res/content/crystal_craft/tests/mod_tests.lua --log-level debug
```

Файл `tests/mod_tests.lua`:

```lua
local crystal_id = block.index("crystal_craft:power_crystal")
assert(crystal_id > 0, "Блок power_crystal не зарегистрирован")

local durability = block.properties[crystal_id]["base:durability"]
assert(durability == 2.0, "Неверная прочность блока")

local shard_id = item.index("crystal_craft:crystal_shard")
assert(shard_id > 0, "Предмет crystal_shard не зарегистрирован")

print("[OK] Все тесты успешно пройдены")
```

### Типичные ошибки в logs/latest.log:

| Ошибка в логе | Причина | Решение |
| :--- | :--- | :--- |
| `unknown texture 'blocks:name'` | В JSON указано расширение файла с точкой. | Указывать только базовое имя: `"texture": "name"`. |
| `attempt to index global '_G'` | Переменная или функция объявлена глобально. | Добавить ключевое слово `local`. |
| Розовые текстуры на блоке | Разрешение текстуры не кратно степени двойки. | Использовать размеры 16x16, 32x32 или 64x64 пикселей в формате RGBA. |
