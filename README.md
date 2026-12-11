<p align="center"><img src="banner.png" alt="AutoGG" width="100%"></p>

# AutoGG — Fabric 1.21.11

[![Release](https://img.shields.io/github/v/release/Zimberkik/Auto-GG-mod?label=download&color=2ea44f)](https://github.com/Zimberkik/Auto-GG-mod/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Minecraft](https://img.shields.io/badge/Minecraft-1.21.11-62B47A?style=flat-square&logo=minecraft&logoColor=white)
![Fabric](https://img.shields.io/badge/Fabric-0.16%2B-DBB69C?style=flat-square)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

Writes **gg** in chat when a match ends. Client-side Fabric mod, no server install needed.

## Triggers

The mod listens to chat and sends `gg` when it sees:

- `Match Complete`
- `Match Results`
- `Победа за…`

Tested on **MCpvpclub**, **mineblaze** and **mineman**.

## Features

- **`G` toggles the mod** on/off (rebindable in Options → Controls → AutoGG)
- **3-second anti-spam** — one `gg` per match, not per message
- **Client-side only** — works on any server that sends those messages

## Requirements

| | |
|---|---|
| Minecraft | 1.21.11 |
| Loader | Fabric Loader 0.16+ |
| Dependency | [Fabric API](https://modrinth.com/mod/fabric-api) |
| Java | 21 |

## Install

1. Install Fabric Loader for Minecraft 1.21.11.
2. Drop `fabric-api-*.jar` and `autogg-1.0.0.jar` into `.minecraft/mods`.
3. Launch the game. Press `G` in a match to check that it's on.

## Build from source

```
gradlew build
```

The jar appears in `build/libs/`. Sources: `autogg-source.zip` in this repository.

## License

MIT — see [LICENSE](LICENSE).

---

## 🇷🇺 Русский

Пишет **gg** в чат, когда игра заканчивается. Клиентский мод для Fabric, на сервере ничего ставить не нужно.

### Триггеры

Мод слушает чат и отправляет `gg`, когда видит:

- `Match Complete`
- `Match Results`
- `Победа за…`

Проверено на **MCpvpclub**, **mineblaze** и **mineman**.

### Возможности

- **`G` включает/выключает мод** (переназначается в Настройки → Управление → AutoGG)
- **Антиспам на 3 секунды** — одно `gg` на матч, а не на каждое сообщение
- **Только клиент** — работает на любом сервере, который присылает эти сообщения

### Требования

| | |
|---|---|
| Minecraft | 1.21.11 |
| Загрузчик | Fabric Loader 0.16+ |
| Зависимость | [Fabric API](https://modrinth.com/mod/fabric-api) |
| Java | 21 |

### Установка

1. Поставь Fabric Loader для Minecraft 1.21.11.
2. Закинь `fabric-api-*.jar` и `autogg-1.0.0.jar` в `.minecraft/mods`.
3. Запусти игру. Нажми `G` в матче — проверишь, что мод включён.

### Сборка из исходников

```
gradlew build
```

Jar появится в `build/libs/`. Исходники: `autogg-source.zip` в этом репозитории.

### Лицензия

MIT — см. [LICENSE](LICENSE).
