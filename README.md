# PS4 Launcher

**Завершённый личный лаунчер игр для Windows в стиле PS4.**

**A completed personal PS4-style game launcher for Windows.**

[Русский](#русский) · [English](#english) · [Скриншоты](#screenshots) · [Лицензия](LICENSE)

> **Это не эмулятор PS4.** Лаунчер запускает обычные Windows-игры.
>
> **This is not a PS4 emulator.** It launches regular Windows games.

![Библиотека PS4 Launcher](screenshots/02-library.jpg)

## Статус проекта · Project status

**RU.** Личный проект завершён как персональный срез и заморожен на неопределённый срок. Этот репозиторий — витрина, а не публичный релиз. Исходники, сборка, ключи, пользовательские данные и проприетарные активы здесь не публикуются. Дата общественной версии отсутствует; перед ней потребуются общая оптимизация под другое железо, расширенная проверка и отдельный аудит прав.

**EN.** The personal project is complete as a personal snapshot and frozen for an indefinite period. This repository is a showcase, not a public release. Source code, builds, keys, user data and proprietary assets are not published here. There is no public-release date; a future public version would require general-hardware optimization, broader acceptance testing and a separate rights review.

<a id="screenshots"></a>

## Скриншоты · Screenshots

Снимки текущего личного лаунчера, отобраны из 47 предоставленных кадров.

Screenshots from the current personal launcher, curated from 47 supplied captures.

### Приветствие и библиотека · Welcome and library

| Приветствие · Welcome | Библиотека · Library |
|:---:|:---:|
| ![Приветствие](screenshots/01-welcome.jpg) | ![Библиотека](screenshots/02-library.jpg) |

### Страница игры и Options · Game page and Options

| Страница игры · Game page | Options |
|:---:|:---:|
| ![Страница игры](screenshots/03-game-page.jpg) | ![Options](screenshots/04-options.jpg) |

### Производительность NVIDIA · NVIDIA performance

| Основная страница · Main page | Пресеты DLSS · DLSS presets |
|:---:|:---:|
| ![Производительность](screenshots/05-performance.jpg) | ![Пресеты DLSS](screenshots/06-performance-dlss.jpg) |

| Режим FPS · FPS modes |
|:---:|
| ![Режим FPS](screenshots/07-performance-fps.jpg) |

### Добавление игры · Adding a game

| Выбор файла · File browser | Системное ожидание · System loading |
|:---:|:---:|
| ![Выбор файла](screenshots/08-add-files.jpg) | ![Добавление игры](screenshots/09-add-loading.jpg) |

| Поиск издания · Edition search |
|:---:|
| ![Поиск издания](screenshots/10-add-editions.jpg) |

### Обложки и фоны · Covers and backgrounds

| Источник обложки · Cover source | Выбор обложки · Cover picker |
|:---:|:---:|
| ![Источник обложки](screenshots/11-cover-sources.jpg) | ![Выбор обложки](screenshots/12-cover-picker.jpg) |

| Выбор фона · Background picker |
|:---:|
| ![Выбор фона](screenshots/13-background-picker.jpg) |

### «Что нового» · What's New

| Лента PSN · PSN feed | Страница игры · Game hub |
|:---:|:---:|
| ![Что нового](screenshots/14-whats-new-feed.jpg) | ![Страница игры в What's New](screenshots/15-whats-new-hub.jpg) |

### Уведомления и клавиатура · Notifications and keyboard

| Всплывающая плашка · Toast | Экранная клавиатура · On-screen keyboard |
|:---:|:---:|
| ![Уведомление](screenshots/16-notification-toast.jpg) | ![Экранная клавиатура](screenshots/23-on-screen-keyboard.jpg) |

### Профиль и системные страницы · Profile and system pages

| Профиль · Profile | Звук · Sound |
|:---:|:---:|
| ![Профиль](screenshots/17-profile.jpg) | ![Звук](screenshots/18-sound.jpg) |

| Дисплеи · Displays | Запуск · Startup |
|:---:|:---:|
| ![Дисплеи](screenshots/19-displays.jpg) | ![Запуск](screenshots/20-startup.jpg) |

| Питание · Power | Темы · Themes |
|:---:|:---:|
| ![Питание](screenshots/21-power.jpg) | ![Темы](screenshots/22-themes.jpg) |

<a id="русский"></a>

## Русский

### О проекте

PS4 Launcher — личная оболочка для Windows-игр: горизонтальная библиотека, страницы игр, собственный файловый браузер, PSN-лента, системные страницы и управление с клавиатуры или геймпада. Интерфейс лаунчера — на русском.

Это завершённый **личный** срез, а не универсальная сборка. Проект настроен и проверяется на компьютере владельца; совместимость с произвольным железом не заявляется.

### Что реализовано

- **Библиотека и страницы игр.** Горизонтальная лента обложек, анимированный выбор, Game Hub с обложкой, артом, описанием, жанрами, разработчиком, издателем, датой выхода, временем в игре и последним запуском.
- **Options.** Переименование, выбор обложки и фона, путь к EXE, аргументы запуска, производительность и удаление из библиотеки. Избранного в текущей версии нет.
- **Добавление игр.** Встроенный браузер дисков и папок, выбор EXE, поиск издания в PSN с резервным IGDB для PC, системный экран ожидания и автоматический подбор метаданных и изображений.
- **Кеш изображений.** Оригиналы и экранные производные хранятся в версионированном кеше; повторные открытия переиспользуют готовые файлы. Ручной выбор не перезаписывается автоматическим, незавершённые записи восстанавливаются, невостребованные ресурсы удаляются только внутри кеша.
- **«Что нового».** Публичная лента PSN с новинками и хитами, отдельные страницы игр, галерея и полноэкранный просмотр скриншотов. Локальные preview-производные уменьшают декодирование полных оригиналов.
- **Волна и темы.** Прямой перенос WebGL2-рендера openPS4 на данных волны PS4 7.00: 9 664 вершины, 17 458 треугольников, 96 костей, позы камеры и цикл 266,67 секунды. Восемь цветовых тем основаны на оригинальных ассетах PS4 7.00 с откалиброванными палитрами волны. Видео-тем нет.
- **Ввод, запуск и возврат.** Только клавиатура и геймпад; свежее нажатие PS/Home после нейтрального состояния, приоритет XInput/браузера, read-only HID-фолбэк для DS4 владельца, hot-swap и восстановление фокуса. Запуск игры, обнаружение окна, двухфазный возврат и учёт времени работают через существующий мост. Встроенный эмулятор контроллера не поставляется.
- **Системные страницы.** Профиль и аватары, уведомления, музыка и звуки интерфейса, устройство вывода Windows, режимы дисплеев и монитор лаунчера, автозапуск, экспериментальное скрытие рабочего стола, питание. История уведомлений находится во временном профиле WebView2 и не сохраняется между обычными запусками.
- **Производительность NVIDIA.** Лимит FPS, пресеты DLSS, версия библиотеки, обновление и откат через CLI-мост NvidiaGameProfiler 2.1. Это функции для NVIDIA; реальные записи в драйвер ещё требуют отдельной приёмки.

### Что проверено

- 29 ноября 2026 года прошли 39 сценариев выбора обложек и адресный набор проверок клавиатуры/геймпада без зарегистрированных JS-ошибок.
- Локальный handoff фиксирует нативные WebView2-прогоны запуска/возврата, сохранение времени игры, передачу фокуса и поведение ресурсов во время игры.
- Это не сертификация публичного релиза. Длинные реальные игровые сессии, Alt-Tab, reconnect и sleep/resume физического контроллера, живые записи NVIDIA, многомониторные переключения и восстановление рабочего стола остаются отдельными пунктами приёмки.
- Предыдущий упакованный кандидат заменён более поздними исправлениями исходников; нового переносимого пакета здесь нет.

### Технологии

Python, pywebview и Microsoft Edge WebView2; HTML/CSS/JavaScript без фронтенд-сборки. Волна — WebGL2 и прямой перенос рендера openPS4. Метаданные и изображения используют PSN, IGDB, Steam и SteamGridDB. Настройки NVIDIA проходят через NvidiaGameProfiler 2.1 CLI.

Сцена 1920×1080 масштабируется целиком, но широкая проверка разных разрешений и DPI не выполнена.

### Публикация и права

В репозитории находятся только README, лицензия, `.gitignore` и скриншоты. Исходники и сборка остаются локальными. Конфигурация с ключами, библиотеки игр, состояние, логи, кеши, записи ввода, полные локальные пути и фирменные ресурсы прошивки не публикуются.

Проект не связан с Sony Interactive Entertainment и не одобрен ею. PlayStation, PS4 и DualShock — торговые марки их владельцев. Обложки, звуки, фирменные и иные проприетарные материалы принадлежат их правообладателям. Разрешение владельца проекта не заменяет разрешение правообладателя; перед любой публичной сборкой права необходимо проверить отдельно.

<a id="english"></a>

## English

### About

PS4 Launcher is a personal Windows game shell with a horizontal library, game pages, a built-in file browser, a PSN feed, system pages and keyboard/gamepad-only controls. The launcher UI is Russian.

This is a completed **personal** snapshot, not a universal build. It is tuned to and tested on its owner's computer; compatibility with arbitrary hardware is not claimed.

### Implemented functionality

- **Library and game pages.** A horizontal cover row, animated selection and a Game Hub with cover, artwork, description, genres, developer, publisher, release date, playtime and last launch.
- **Options.** Rename, cover/background selection, EXE path, launch arguments, Performance and removal from the library. Favorites are not part of the current version.
- **Adding games.** A built-in drive/folder/EXE browser, PSN edition search with IGDB fallback for PC, a system loading screen and automatic metadata/artwork preparation.
- **Image cache.** Originals and screen-sized derivatives live in a versioned cache; repeated opens reuse prepared files. Manual choices are not overwritten automatically, interrupted writes are recovered, and unused resources are collected only inside the cache.
- **What's New.** A public PSN feed with new releases and hits, game hubs, galleries and fullscreen screenshot viewing. Local preview derivatives reduce decoding of full-resolution originals.
- **Wave and themes.** A direct WebGL2 port of the openPS4 renderer using PS4 7.00 wave data: 9,664 vertices, 17,458 triangles, 96 bones, camera poses and a 266.67-second cycle. Eight color themes use original PS4 7.00 assets with calibrated wave palettes. There are no video themes.
- **Input, launch and return.** Keyboard and gamepad only; fresh PS/Home entry after neutral state, XInput/browser priority, a read-only DS4 HID fallback for the owner's controller, hot-swap and focus repair. Game launch, window detection, two-phase return and playtime tracking use the existing bridge. No controller emulator is bundled.
- **System pages.** Profile and avatars, notifications, music/interface volume, Windows output device, display modes and launcher monitor, startup, experimental desktop-hide mode and power actions. Notification history lives in the temporary WebView2 profile and does not persist across normal launches.
- **NVIDIA performance.** FPS limit, DLSS presets, library version, update and restore through the NvidiaGameProfiler 2.1 CLI bridge. These are NVIDIA-specific features; live driver writes still require separate acceptance.

### Verification

- On 29 November 2026, all 39 cover-picker scenarios and the focused keyboard/gamepad regression suite passed without reported JS errors.
- The local handoff records native WebView2 trials for launch/return, playtime persistence, focus handoff and in-game resource behavior.
- This is not public-release certification. Long real-game sessions, Alt-Tab, physical-controller reconnect and sleep/resume, live NVIDIA writes, multi-monitor switching and desktop recovery remain separate acceptance items.
- The previous packaged candidate is superseded by later source fixes; no new portable package is published here.

### Technology

Python, pywebview and Microsoft Edge WebView2; HTML/CSS/JavaScript without a frontend build step. The wave uses WebGL2 and a direct openPS4 renderer port. Metadata and images use PSN, IGDB, Steam and SteamGridDB. NVIDIA settings go through the NvidiaGameProfiler 2.1 CLI.

The 1920×1080 scene is scaled as a whole, but broad resolution and DPI acceptance has not been completed.

### Publication and rights

The repository contains only the README, license, `.gitignore` and screenshots. Source code and builds remain local. Configuration keys, game libraries, state, logs, caches, input recordings, full local paths and proprietary firmware assets are not published.

This project is not affiliated with or endorsed by Sony Interactive Entertainment. PlayStation, PS4 and DualShock are trademarks of their respective owners. Artwork, audio, branded assets and other proprietary materials belong to their respective rights holders. Project-owner permission does not replace rights-holder permission; any future public build requires a separate rights review.
