# Библиотека *emojis*

Библиотека Luau для работы с внутристрочными эмодзи, иконками предметов/блоков и шорткодами.

```lua
-- Заменяет все шорткоды (например, ":heart:", ":base:stick:") в строке на соответствующие Unicode PUA глифы.
-- Нераспознанные шорткоды остаются без изменений.
emojis.resolve(text: string) -> string

-- Проверяет, зарегистрирован ли эмодзи или текстура с данным именем/шорткодом в движке.
-- Поддерживает как короткие имена ("heart", "stick"), так и имена в двоеточиях (":heart:").
emojis.has(name: string) -> bool

-- Возвращает массив имён всех доступных в движке эмодзи и текстур.
-- Опциональный параметр pack_id позволяет отфильтровать список по конкретному контент-паку.
emojis.list([pack_id: string]) -> {string}
```

---

## Примеры использования

### 1. Подготовка сообщений для чата или всплывающих подсказок

```lua
local function announceReward(playerName, coins, itemName)
    local rawMessage = string.format(
        "Игрок %s получил %d :coin: и предмет :%s:!",
        playerName, coins, itemName
    )
    -- Преобразует шорткоды в глифы перед отправкой в чат или GUI
    local formatted = emojis.resolve(rawMessage)
    chat.post(formatted)
end

announceReward("Steve", 50, "base:stick")
```

### 2. Проверка доступности иконки перед использованием

```lua
local iconName = "special_badge"
if emojis.has(iconName) then
    label:set_text("Статус: :" .. iconName .. ": Активен")
else
    label:set_text("Статус: [В сети]")
end
```

### 3. Получение списка эмодзи контент-пака

```lua
-- Получить все эмодзи базового пака
local baseIcons = emojis.list("base")
print("Доступно базовых иконок:", #baseIcons)
for _, name in ipairs(baseIcons) do
    print(" - " .. name)
end

-- Получить вообще все зарегистрированные текстуры и эмодзи со всех паков
local allIcons = emojis.list()
```
