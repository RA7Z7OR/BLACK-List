<div align="center">

# BLACKLIST OS

**A personal productivity workspace with a task manager, virtual desktop, and audio player.**  
**Персональное рабочее пространство с планировщиком задач, виртуальным рабочим столом и аудиоплеером.**

<p>
  <img alt="Platform" src="https://img.shields.io/badge/platform-web-FF6A00">
  <img alt="Interface" src="https://img.shields.io/badge/interface-Russian-FFA51F">
  <img alt="Installation" src="https://img.shields.io/badge/installation-not%20required-2ea44f">
  <img alt="Storage" src="https://img.shields.io/badge/data-local%20only-22D3FF">
</p>

**MOST WANTED WORKSPACE**

</div>

---

## English

BLACKLIST OS is a browser-based personal workspace that brings task planning, a desktop-like file space, and an audio player together in one dark, customizable interface.

Organize goals by priority and status, keep files and notes on your virtual desktop, and manage your music with playback controls, an equalizer, and an audio trimmer. Your workspace is stored locally in the browser.

### Features

#### Task manager
- Create goals with notes, deadlines, estimated time, project tags, and checklists.
- Assign a priority level — the app calls it a **wanted level**.
- Track tasks through three statuses: **Wanted**, **In progress**, and **Closed**.
- Switch between list and Kanban board views.
- Search, filter, and sort tasks by status, priority, project, deadline, creation date, or title.
- Save frequently used filter combinations as custom views.
- Select multiple tasks and apply bulk actions.

#### Virtual desktop
- Upload files and organize them in folders.
- Create and edit desktop notes.
- Add an image or video wallpaper and adjust its appearance.
- Move and arrange desktop items, use selection, and access context actions.
- Drag files from your computer into the desktop area.

#### Audio player
- Import audio files and organize them into playlists.
- Use playback controls and playback speed settings.
- Adjust sound with a multi-band equalizer and presets.
- Trim tracks visually using a waveform selection.
- Apply fade-in and fade-out to trimmed audio.
- Export selected audio segments as **16-bit WAV** or save them to the local library.
- Switch between spectrum, waveform, and radial visualizations.

#### Personalization and data
- Customize the interface accent color and motion settings.
- Toggle film grain, scan lines, desktop grid, and interface sounds.
- Keep tasks, playlists, and settings in browser local storage.
- Keep uploaded files, music, and wallpaper in IndexedDB.
- Export and import workspace data as JSON.

### Getting started

1. Download or clone this repository:
   ```bash
   git clone https://github.com/RA7Z7OR/BLACK-List.git
   cd BLACK-List
   ```
2. Open `index.html` in a modern desktop browser.
3. Start adding goals, arranging your desktop, or importing audio.

No build step, package installation, or backend service is required for the current single-file application.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt + 1…4` | Switch between sections |
| `Ctrl + N` | Create a new goal |
| `/` | Focus task search |
| `Space` | Play / pause |
| `← / →` | Seek audio by 5 seconds |
| `Alt + P` | Toggle the player window |
| `Ctrl + A` | Select all items on the desktop |
| `F2` | Rename selected desktop item |
| `Delete` | Delete selected desktop items |
| `Ctrl + C / X / V` | Copy / cut / paste desktop items |
| `Esc` | Close the current window or menu |
| `Ctrl + V` | Paste a file from the system clipboard |

### Project information

| Property | Value |
|---|---|
| Project | BLACKLIST OS |
| Platform | Web |
| Main file | `index.html` |
| Interface | Russian |
| Storage | localStorage + IndexedDB |
| Creator | DIMONCHIK3D |

### Privacy and storage

BLACKLIST OS is designed to keep workspace data in the browser:

- Tasks, playlists, and settings are stored in `localStorage`.
- Files, audio, and desktop wallpaper are stored in IndexedDB.
- The application does not require an account or a project backend.
- JSON export includes tasks, projects, playlists, and settings. Binary files remain in the current browser storage.

Clearing browser site data or using a different browser/profile may remove or make local data unavailable. Export your JSON data and keep copies of important files when needed.

### Documentation

- [User guide](docs/USER_GUIDE.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

### Repository structure

```text
BLACK-List/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── pull_request_template.md
├── docs/
│   └── USER_GUIDE.md
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── README.md
└── index.html
```

### Feedback

Found a bug or have an idea? Open an Issue in this repository and include clear steps to reproduce the problem, your browser, and any relevant screenshots. Use the repository templates for bug reports and feature requests.

---

## Русский

BLACKLIST OS — браузерное персональное рабочее пространство, которое объединяет планировщик задач, виртуальный рабочий стол с файлами и заметками, а также мультимедийный плеер в одном тёмном настраиваемом интерфейсе.

Организуй цели по приоритету и статусам, храни файлы и заметки на виртуальном рабочем столе, управляй музыкой с помощью плеера, эквалайзера и инструмента обрезки. Данные рабочего пространства сохраняются локально в браузере.

### Возможности

#### Планировщик задач
- Создание целей с заметками, сроками, оценкой времени, проектами и чек-листами.
- Назначение приоритета — в интерфейсе он называется **уровнем розыска**.
- Три статуса задач: **В розыске**, **В работе** и **Закрыто**.
- Два режима отображения: список и Kanban-доска.
- Поиск, фильтрация и сортировка по статусу, приоритету, проекту, сроку, дате создания и названию.
- Сохранение часто используемых комбинаций фильтров в виде представлений.
- Массовое выделение задач и групповые действия.

#### Виртуальный рабочий стол
- Загрузка файлов и организация их по папкам.
- Создание и редактирование заметок прямо на рабочем столе.
- Установка изображения или видео в качестве обоев и настройка их отображения.
- Перемещение и расположение объектов, рамочное выделение и контекстные действия.
- Перетаскивание файлов с компьютера в область рабочего стола.

#### Аудиоплеер
- Импорт аудиофайлов и организация музыки по плейлистам.
- Управление воспроизведением и скоростью.
- Настройка звучания с помощью многополосного эквалайзера и пресетов.
- Визуальная обрезка треков по форме звуковой волны.
- Настройка плавного появления и затухания звука (fade-in / fade-out).
- Экспорт выбранного фрагмента в **WAV 16 bit** или сохранение в локальную медиатеку.
- Визуализация в режимах спектра, осциллограммы и радиального отображения.

#### Персонализация и данные
- Настройка акцентного цвета интерфейса и режима анимаций.
- Переключение плёночного зерна, скан-линий, сетки рабочего стола и звуков интерфейса.
- Задачи, плейлисты и настройки сохраняются в localStorage браузера.
- Загруженные файлы, музыка и обои хранятся в IndexedDB.
- Экспорт и импорт данных рабочего пространства в формате JSON.

### Быстрый запуск

1. Скачай или клонируй репозиторий:
   ```bash
   git clone https://github.com/RA7Z7OR/BLACK-List.git
   cd BLACK-List
   ```
2. Открой файл `index.html` в современном настольном браузере.
3. Добавляй цели, настраивай рабочий стол или импортируй музыку.

Для текущей версии приложения не нужны сборка, установка пакетов или серверная часть.

### Горячие клавиши

| Сочетание | Действие |
|---|---|
| `Alt + 1…4` | Переключение между разделами |
| `Ctrl + N` | Создать новую цель |
| `/` | Перейти к поиску задач |
| `Space` | Воспроизведение / пауза |
| `← / →` | Перемотка на 5 секунд |
| `Alt + P` | Открыть или закрыть окно плеера |
| `Ctrl + A` | Выделить всё на рабочем столе |
| `F2` | Переименовать выбранный объект |
| `Delete` | Удалить выбранные объекты |
| `Ctrl + C / X / V` | Копировать / вырезать / вставить объекты рабочего стола |
| `Esc` | Закрыть текущее окно или меню |
| `Ctrl + V` | Вставить файл из системного буфера обмена |

### Информация о проекте

| Параметр | Значение |
|---|---|
| Проект | BLACKLIST OS |
| Платформа | Web |
| Главный файл | `index.html` |
| Интерфейс | Русский |
| Хранилище | localStorage + IndexedDB |
| Автор | DIMONCHIK3D |

### Конфиденциальность и хранение данных

BLACKLIST OS рассчитан на локальное хранение данных в браузере:

- Задачи, плейлисты и настройки сохраняются в `localStorage`.
- Файлы, музыка и фон рабочего стола сохраняются в IndexedDB.
- Для работы приложения не нужны аккаунт или сервер проекта.
- JSON-экспорт включает задачи, проекты, плейлисты и настройки. Бинарные файлы остаются в хранилище текущего браузера.

Очистка данных сайта или переход в другой браузер/профиль может привести к потере доступа к локальным данным. При необходимости регулярно экспортируй JSON и храни резервные копии важных файлов.

### Документация

- [Руководство пользователя](docs/USER_GUIDE.md)
- [История изменений](CHANGELOG.md)
- [Как предложить изменение](CONTRIBUTING.md)

### Структура репозитория

```text
BLACK-List/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── pull_request_template.md
├── docs/
│   └── USER_GUIDE.md
├── .gitignore
├── CHANGELOG.md
├── CONTRIBUTING.md
├── README.md
└── index.html
```

### Обратная связь

Нашёл ошибку или хочешь предложить улучшение? Создай Issue в этом репозитории. Опиши шаги для повторения проблемы, укажи браузер и приложи скриншоты, если они помогут разобраться. Для сообщений об ошибках и предложений используй шаблоны репозитория.

---

<div align="center">
  <sub>BLACKLIST OS — track your goals. Control your space. Own your workflow.</sub><br>
  <sub>Следи за целями. Управляй своим пространством. Контролируй свой рабочий процесс.</sub><br>
  <sub>Made by DIMONCHIK3D</sub>
</div>
