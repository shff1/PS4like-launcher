# PS4 Launcher

**Личный лаунчер Windows-игр в стиле PS4**

**A personal PS4-style launcher for Windows games**

[Русский](#русский) · [English](#english) · [Скриншоты](#screenshots) · [Лицензия](LICENSE)

> **Это не эмулятор PS4.** Лаунчер запускает обычные Windows-игры.
>
> **This is not a PS4 emulator.** It launches regular Windows games.

> **Проект не заброшен — он на паузе.** Сейчас это личная сборка под один конкретный ПК, и публичный релиз отложен на неопределённое время: лаунчер ещё нужно адаптировать и проверить на других компьютерах и версиях Windows. Репозиторий остаётся витриной проекта.
>
> **The project is paused, not abandoned.** Right now this is a personal build for one specific PC, and a public release is postponed indefinitely: the launcher still needs to be adapted and tested on other computers and Windows versions. This repository remains the project's showcase.

![Библиотека PS4 Launcher · Library](screenshots/02-library.jpg)

<a id="русский"></a>

## Русский

PS4 Launcher — оболочка для Windows-игр в привычном консольном стиле: горизонтальная библиотека, страницы игр, лента «Что нового» и системные страницы. Лаунчер сделан для личного использования, его интерфейс — на русском.

### Почему релиз отложен

Лаунчер создавался и проверялся на одном компьютере, поэтому многие его части зависят от конкретного окружения: видеокарты, драйверов, экранов, контроллеров и версии Windows. Для публичной версии их нужно сделать универсальными и проверить на разных ПК. Это главная причина, по которой релиз отложен, хотя проект не заброшен.

- **Другое железо и Windows.** Запуск игр, распознавание окна игры, автозапуск и скрытие рабочего стола проверены только на одной конфигурации.
- **Производительность.** Лимит FPS и DLSS работают только на видеокартах NVIDIA и через отдельный личный инструмент; для других карт и драйверов нужно своё решение, а на чужих ПК ещё и права администратора.
- **Экраны.** Интерфейс рассчитан на эталонные 1920×1080; другие разрешения, масштабирование Windows и несколько мониторов ещё не проверены.
- **Контроллеры.** Поддержка геймпадов настроена под конкретные устройства; переподключение и сон/пробуждение не проверены.
- **Права и сборка.** Часть графики и звука взята из PS4, поэтому перед публикацией нужна проверка прав; готовой переносимой сборки пока нет.

### Что уже работает

- **Библиотека и страницы игр.** Горизонтальная лента обложек с анимированным выбором; страница игры с обложкой, артом, описанием, метаданными, временем в игре и последним запуском.
- **Добавление игр.** Выбор EXE, поиск изданий в PSN с запасным вариантом IGDB, автоматический подбор описаний и изображений.
- **Options.** Переименование, обложка и фон, путь к EXE, аргументы запуска, производительность и удаление из библиотеки.
- **«Что нового».** Лента PSN с новинками и хитами, галереи и полноэкранный просмотр скриншотов.
- **Волна и темы.** Волна WebGL2 на данных PS4 7.00 и восемь цветовых тем на оригинальных ассетах PS4 7.00.
- **Управление и запуск.** Клавиатура, геймпад и экранная клавиатура; запуск игры, возврат в лаунчер и учёт времени.
- **Системные страницы.** Профиль, уведомления, звук, дисплеи, автозапуск, скрытие рабочего стола и питание.
- **Производительность NVIDIA.** Лимит FPS, пресеты DLSS, обновление и восстановление DLSS DLL для каждой игры.

### Технологии

Python, CEF/DXGI, WebView2 fallback; HTML/CSS/JavaScript без фронтенд-сборки. Описания и изображения — из PSN, IGDB, Steam и SteamGridDB, настройки NVIDIA — через CLI-мост NvidiaGameProfiler 2.1.

<a id="english"></a>

## English

PS4 Launcher is a Windows game shell that looks and feels like a console: a horizontal library, game pages, a What's New feed and system pages. It is built for personal use, and its interface is in Russian.

### Why the release is on hold

The launcher was built and tested on a single computer, so many of its parts depend on one specific environment: the GPU, drivers, displays, controllers and the Windows version. For a public version these parts need to become universal and be tested on different PCs. That is the main reason the release is on hold, although the project is not abandoned.

- **Other hardware and Windows.** Game launch, game window detection, startup and desktop hiding have only been tested on one configuration.
- **Performance.** The FPS limit and DLSS work only on NVIDIA GPUs and through a separate personal tool; other GPUs and drivers need their own solution, and other PCs also need administrator rights.
- **Screens.** The interface is designed for a reference 1920×1080; other resolutions, Windows scaling and multiple monitors are not tested yet.
- **Controllers.** Gamepad support is tuned to specific devices; reconnects and sleep/wake are not tested yet.
- **Rights and packaging.** The installer and portable package are for private use. Some graphics and sounds come from the PS4, and public distribution requires the appropriate permissions.

### What works today

- **Library and game pages.** A horizontal cover row with animated selection; a game page with cover, artwork, description, metadata, playtime and last launch.
- **Adding games.** EXE selection, PSN edition search with IGDB fallback, and automatic descriptions and images.
- **Options.** Rename, cover and background, EXE path, launch arguments, performance settings and removal from the library.
- **What's New.** A PSN feed with new releases and hits, galleries and fullscreen screenshot viewing.
- **Wave and themes.** A WebGL2 wave built from PS4 7.00 data and eight color themes on original PS4 7.00 assets.
- **Controls and launch.** Keyboard, gamepad and an on-screen keyboard; game launch, return to the launcher and playtime tracking.
- **System pages.** Profile, notifications, sound, displays, startup, desktop hiding and power.
- **NVIDIA performance.** Per-game FPS limits, DLSS presets, and DLSS DLL update and restore.

### Technology

Python with CEF/DXGI as the default Windows host and WebView2 as the fallback. The interface uses HTML/CSS/JavaScript without a frontend build step. Descriptions and images come from PSN, IGDB, Steam and SteamGridDB. NVIDIA settings go through the NvidiaGameProfiler 2.1 CLI bridge.

<a id="screenshots"></a>

## Скриншоты · Screenshots

### Библиотека и страницы игр · Library and game pages

| &nbsp; | &nbsp; | &nbsp; |
|:---:|:---:|:---:|
| ![Приветствие](screenshots/01-welcome.jpg)<br>Приветствие · Welcome | ![Библиотека](screenshots/02-library.jpg)<br>Библиотека · Library | ![Страница игры](screenshots/03-game-page.jpg)<br>Страница игры · Game page |
| ![Options](screenshots/04-options.jpg)<br>Options | ![Лента PSN](screenshots/14-whats-new-feed.jpg)<br>«Что нового» · What's New | ![Страница в ленте](screenshots/15-whats-new-hub.jpg)<br>Страница игры в ленте · Hub page |

### Добавление и оформление игры · Adding and styling a game

| &nbsp; | &nbsp; | &nbsp; |
|:---:|:---:|:---:|
| ![Выбор файла](screenshots/08-add-files.jpg)<br>Выбор файла · File browser | ![Системное ожидание](screenshots/09-add-loading.jpg)<br>Ожидание · Loading | ![Переименование](screenshots/10-rename-game.jpg)<br>Переименование · Renaming |
| ![Источник обложки](screenshots/11-cover-sources.jpg)<br>Источник обложки · Cover source | ![Выбор обложки](screenshots/12-cover-picker.jpg)<br>Выбор обложки · Cover picker | ![Выбор фона](screenshots/13-background-picker.jpg)<br>Выбор фона · Background picker |

### Производительность NVIDIA · NVIDIA performance

| &nbsp; | &nbsp; | &nbsp; |
|:---:|:---:|:---:|
| ![Производительность](screenshots/05-performance.jpg)<br>Производительность · Performance | ![Пресеты DLSS](screenshots/06-performance-dlss.jpg)<br>Пресеты DLSS · DLSS presets | ![Режим FPS](screenshots/07-performance-fps.jpg)<br>Режим FPS · FPS modes |

### Система и темы · System and themes

| &nbsp; | &nbsp; | &nbsp; |
|:---:|:---:|:---:|
| ![Плашка](screenshots/16-notification-toast.jpg)<br>Всплывающая плашка · Toast | ![Профиль](screenshots/17-profile.jpg)<br>Профиль · Profile | ![Звук](screenshots/18-sound.jpg)<br>Звук · Sound |
| ![Дисплеи](screenshots/19-displays.jpg)<br>Дисплеи · Displays | ![Запуск](screenshots/20-startup.jpg)<br>Запуск · Startup | ![Питание](screenshots/21-power.jpg)<br>Питание · Power |
| ![Темы](screenshots/22-themes.jpg)<br>Темы · Themes | ![Экранная клавиатура](screenshots/23-on-screen-keyboard.jpg)<br>Экранная клавиатура · On-screen keyboard | &nbsp; |

## Репозиторий и права · Repository and rights

**RU.** Здесь только витрина: README, скриншоты и [лицензия](LICENSE). Исходники, сборки и личные данные лаунчера не публикуются. Проект не связан с Sony Interactive Entertainment и не одобрен ею. PlayStation, PS4 и DualShock — торговые марки их владельцев; обложки, звук и другие материалы принадлежат правообладателям.

**EN.** This repository is a showcase only: the README, screenshots and [license](LICENSE). Launcher source code, builds and personal data are not published. The project is not affiliated with or endorsed by Sony Interactive Entertainment. PlayStation, PS4 and DualShock are trademarks of their respective owners; artwork, audio and other materials belong to their rights holders.

Оригинальный текст и код проекта — по лицензии [MIT](LICENSE); сторонние материалы в неё не входят.

Original project text and code are [MIT-licensed](LICENSE); third-party materials are not covered.
