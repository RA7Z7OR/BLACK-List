# BLACKLIST OS — User Guide / Руководство пользователя

[English](#english) · [Русский](#русский)

---

## English

### 1. Open the workspace

Open `index.html` in a modern desktop browser. The project is a single-file web application and does not need a build process or backend.

### 2. Manage goals

Open the **Tasks** section and create a goal. A goal can include:
- Title and notes
- Wanted level (priority)
- Status: Wanted, In progress, or Closed
- Estimated time and due date
- Project tag
- Checklist items

Use the toolbar to search, filter, and sort. Switch between **List** and **Board**. On the board, drag a card to another column to change its status. Save a useful filter setup as a view for quick access.

### 3. Use the virtual desktop

Open **Desktop** to upload files, create folders, add notes, and set a wallpaper. Drag items to arrange them. The desktop supports marquee selection, context menus, and opening an item with a double-click. You can also drag files from your operating system into the desktop.

The wallpaper picker supports JPG, PNG, WEBP, GIF, MP4, and WEBM. Video wallpapers play muted in a loop.

### 4. Listen to and edit audio

Open the player and add audio files to your library. Create playlists and use the playback controls. The equalizer includes presets and custom settings.

In the trimming panel, choose a track and adjust the selection boundaries on the waveform. Set fade-in and fade-out if needed, preview the selected segment, then export it as a 16-bit WAV file or save it to the library.

### 5. Customize and back up

In **System / Configuration**, change the accent color, animation mode, visual effects, desktop grid, and interface sound settings.

Use **Export JSON** to back up tasks, projects, playlists, and settings. **Import JSON** restores that data. Files, music, and wallpaper are stored separately in the browser's IndexedDB and are not included in the JSON export.

### 6. Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt + 1…4` | Switch sections |
| `Ctrl + N` | New goal |
| `/` | Task search |
| `Space` | Play / pause |
| `← / →` | Seek ±5 seconds |
| `Alt + P` | Player window |
| `Ctrl + A` | Select all desktop items |
| `F2` | Rename selected item |
| `Delete` | Delete selected items |
| `Ctrl + C / X / V` | Copy / cut / paste desktop items |
| `Esc` | Close window or menu |
| `Ctrl + V` | Paste a file from the OS clipboard |

---

## Русский

### 1. Запуск рабочего пространства

Открой файл `index.html` в современном настольном браузере. Проект представляет собой веб-приложение в одном HTML-файле: сборка и серверная часть не требуются.

### 2. Работа с целями

Перейди в раздел **Задачи** и создай цель. Для неё можно указать:
- Название и заметки
- Уровень розыска (приоритет)
- Статус: В розыске, В работе или Закрыто
- Оценку времени и срок выполнения
- Проект
- Пункты чек-листа

Используй панель инструментов для поиска, фильтрации и сортировки. Переключайся между режимами **Список** и **Доска**. На доске перетащи карточку в другую колонку, чтобы изменить её статус. Полезную комбинацию фильтров можно сохранить как отдельное представление.

### 3. Виртуальный рабочий стол

Открой раздел **Рабочий стол**, чтобы загружать файлы, создавать папки и заметки, а также устанавливать обои. Перетаскивай объекты, чтобы менять их расположение. Поддерживаются рамочное выделение, контекстное меню и открытие объекта двойным щелчком. Также можно перетаскивать файлы прямо из операционной системы.

Для обоев поддерживаются JPG, PNG, WEBP, GIF, MP4 и WEBM. Видео воспроизводится без звука по кругу.

### 4. Прослушивание и обработка аудио

Открой плеер и добавь аудиофайлы в медиатеку. Создавай плейлисты и управляй воспроизведением. В эквалайзере доступны пресеты и пользовательские настройки.

В панели обрезки выбери трек и настрой границы фрагмента на звуковой волне. При необходимости добавь плавное появление или затухание звука, прослушай результат и экспортируй его в WAV 16 bit либо сохрани в медиатеку.

### 5. Настройки и резервное копирование

В разделе **Система / Конфигурация** можно изменить акцентный цвет, режим анимаций, визуальные эффекты, сетку рабочего стола и звуки интерфейса.

Используй **Экспорт JSON**, чтобы сохранить задачи, проекты, плейлисты и настройки. **Импорт JSON** восстанавливает эти данные. Файлы, музыка и обои хранятся отдельно в IndexedDB браузера и не входят в JSON-экспорт.

### 6. Горячие клавиши

| Сочетание | Действие |
|---|---|
| `Alt + 1…4` | Переключение разделов |
| `Ctrl + N` | Новая цель |
| `/` | Поиск задач |
| `Space` | Воспроизведение / пауза |
| `← / →` | Перемотка ±5 секунд |
| `Alt + P` | Окно плеера |
| `Ctrl + A` | Выделить все объекты рабочего стола |
| `F2` | Переименовать выбранный объект |
| `Delete` | Удалить выбранные объекты |
| `Ctrl + C / X / V` | Копировать / вырезать / вставить объекты рабочего стола |
| `Esc` | Закрыть окно или меню |
| `Ctrl + V` | Вставить файл из буфера ОС |

---

## Storage note / Важно о хранении данных

Workspace data is browser-local. Clearing site data, changing browser profiles, or switching devices can make it unavailable. Keep JSON backups and separate copies of important uploaded files.

Данные рабочего пространства хранятся локально в браузере. Очистка данных сайта, смена профиля или переход на другое устройство могут сделать их недоступными. Храни резервные копии JSON и отдельные копии важных загруженных файлов.
