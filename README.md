# Документация Zilda Engine

> **Zilda Engine** — модульный 3D воксельный движок с компонентной архитектурой (ECS), процедурной генерацией миров с поддержкой 3D-чанков (вертикальных секций 16×16×16), пользовательскими шейдерами (`.shd`) и встроенным скриптовым языком **Luau 0.742** (статическая типизация, JIT CodeGen и нативные буферы).

Для удобного чтения и навигации перейдите в **[Wiki репозитория Zilda-Guid](https://github.com/terrarich2004/Zilda-Guid/wiki)**. Все исходные файлы руководств и спецификаций хранятся в этом репозитории и автоматически синхронизируются с Wiki.

## Основные разделы (на русском)

### Контент и генерация мира
* [Руководство по моддингу](ru/modding-guide.md) — создание контент-паков, блоков, предметов, сущностей и скриптов.
* [Контент-паки](ru/content-packs.md) — структура, зависимости и ресурсы пакетов.
* [Свойства блоков](ru/block-properties.md) и [Модели блоков](ru/block-models.md) — геометрия, освещение, физика, `uv-lock`, `transparency-radius` и `plant-soils`.
* [Текучие блоки и API fluid](ru/fluids.md) — симуляция жидкостей (`classic`, `finite`, `custom`), `waterloggable`, физика потока и Luau API.
* [Свойства предметов](ru/item-properties.md) и [Свойства сущностей](ru/entity-properties.md).
* [3D-модели (.model)](ru/model.md), [Анимации (.anim)](ru/anim.md) и [Риггинг](ru/rigging.md).
* [Генератор мира](ru/world-generator.md) — рельеф, биомы, пещеры, карты высот и структуры.
* [Вертикальные секции и модификаторы генерации](ru/world-generator-sections.md) — расширенная высота мира, 3D-карты плотности и модификаторы паков.

### Графика, звук и интерфейс
* [XML-разметка интерфейса](ru/xml-ui-layouts.md) и [Свойства UI элементов](ru/scripting/ui.md).
* [Шейдеры (libshader)](ru/scripting/builtins/libshader.md), [Пост-эффекты](ru/scripting/builtins/libgfx-posteffects.md) и [Частицы](ru/particles.md).
* [Аудио](ru/audio.md) и [Стили текста](ru/text-styles.md).

### Luau API
* [Основы скриптинга на Luau](ru/scripting.md)
* [world](ru/scripting/builtins/libworld.md) — управление миром, биомы, вертикальные границы и передача чанков.
* [block](ru/scripting/builtins/libblock.md) — работа с блоками, вариантами, состояниями и отложенными тиками.
* [entities](ru/scripting/builtins/libentities.md) — спавн сущностей и компоненты.
* [pathfinding](ru/scripting/builtins/libpathfinding.md) — маршрутизация и размеры агента.
* [file](ru/scripting/builtins/libfile.md), [network](ru/scripting/builtins/libnetwork.md), [inventory](ru/scripting/builtins/libinventory.md).
* [time](ru/scripting/builtins/libtime.md) и [emojis](ru/scripting/builtins/libemojis.md) — календарные события и внутристрочные эмодзи.
* [gui](ru/scripting/builtins/libgui.md) и [hud](ru/scripting/builtins/libhud.md).

### Спецификации и английская версия
* [Формат чанков и вертикальных секций](specs/region_voxels_chunk_spec.md)
* [Формат регионов](specs/region_file_spec.md)
* [Формат фрагментов](specs/fragment_file_spec.md)
* [Формат моделей VEC3](specs/vec3_model_spec.md)
* [Binary JSON Spec](specs/binary_json_spec.md)
* [Протокол отладки](specs/debugging_protocol.md)
* Английская версия документации доступна в каталоге [`en/`](en/).
