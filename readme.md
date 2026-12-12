<a id="english"></a>

# WinManUpdateTool1 - Windows Manual Offline Update Tool

![Version](https://img.shields.io/badge/version-1.0_12_Dec_2026-2ea44f) ![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE) ![OS](https://img.shields.io/badge/Windows-10_/_11-0078D6) ![GUI](https://img.shields.io/badge/GUI-WinForms-00796B)

**WinManUpdateTool1** is a portable PowerShell + WinForms tool for **searching, downloading, installing, and removing Windows updates manually**, without relying on a running Windows Update service and without contacting Microsoft Update / WSUS servers during scanning. Scanning is performed against a local `wsusscn2.cab` catalog via the Windows Update Agent API (`ServerSelection = ssOthers`). Update files are downloaded directly from the Microsoft CDN (or from a local WSUS store) and installed locally using `wusa.exe` / `DISM` / `msiexec`.


<p align="center"><img width="1283" height="941" alt="WinMan2" src="https://github.com/user-attachments/assets/15b299bd-2e06-4cdf-9d77-c716c326db9d" /></p>

**English** | [Русский](#russian)

**Contents:** [Features](#-features) . [Requirements](#-requirements) . [Quick Start](#-quick-start) . [CLI parameters](#-command-line-parameters) . [Version history](#-version-history) . [Usage examples](#-usage-examples)

## ✨ Features

- **Offline scanning** - find missing updates using a local `wsusscn2.cab`. No connection to WSUS or Microsoft Update is required for the scan itself. **Requires administrator rights**: the scan registers its offline scan package in the Windows Update service store (HKLM), so the scan button is disabled without elevation.
- **Download** - fetch update files by direct URLs from `DownloadContents` / `BundledUpdates` (Microsoft CDN). Built-in SHA-1 verification: if a file already exists on disk and its hash matches the file name, it is reused without network round-trips; corrupted files are re-downloaded (up to 3 attempts) and never left on disk. For files without a hash in the name, server-side date verification is used.
- **Download queue** (since 0.7) - updates found by the offline scan can be added to a persistent queue (the **"Download queue"** tab). The queue is saved to `download-queue.json` in the working folder on every change and on exit, so it travels with the portable project folder. On a computer **with Internet access** the tool can be opened **without administrator rights** and the whole queue downloaded with one button: the queued items carry their direct file URLs (Microsoft CDN or the configured WSUS source), so **no catalog and no scan are needed there**. The files land in the same `Updates\KB_XXXXXXXX` subfolders as a local download would. Copy the folder back to the target computer, run **[Scan (offline)]** again - the downloaded updates are recognized ("files already downloaded") - and **[Install selected]**. Downloading the queue never re-fetches files that are already in the `Updates` folder with a matching SHA-1 checksum; the **[Force re-download]** button re-fetches the whole queue from scratch and overwrites the existing copies.
- **Scan + Install** (new in 0.8; the primary action since 1.0) - the leftmost toolbar button, highlighted in green: one click runs the full cycle **scan → download → install**. Use it when the required updates are not yet in the `Updates` folder and you want the tool to fetch them from the configured source (Microsoft CDN or WSUS) and install them immediately. The button respects the same rules as the separate steps: SHA-1 verification, WSUS fallback, per-type installer switches, and exit-code handling. If some updates are already downloaded, only the missing files are fetched.
- **Service menu** (new in 0.9) - **Forced upgrade to 22H2**: on Windows 10 21H2 incl. LTSC 2021 (build 19044) the **[Service]** button downloads the 22H2 Enablement Package (KB5015684, ~0.2 MB) and applies it via `DISM /Add-Package /IgnoreCheck`. Builds 19044 and 19045 share one code base, so the package only flips the version switch (effective after a reboot); `/IgnoreCheck` is needed because the package applicability rules exclude the LTSC editions. A risk warning is shown first. **[Check / download catalog]** keeps the package prefetched and checksum-verified in `Updates\KB5015684`, so the upgrade is ready to run offline.
- **WSUS download mode** (optional) - you can specify a local WSUS server (HTTP or UNC), and the tool will pull files from its `WSUSContent` store. If a file is missing on WSUS, it automatically falls back to the Microsoft CDN.
- **Reboot handling** (improved in 1.0) - after an installation pass that ends with a reboot-required exit code the tool asks *"Reboot the computer now (in 30 seconds)?"* and, on confirmation, sends `shutdown /r /f /t 30`: running applications are force-closed, so the reboot cannot hang on the "closing apps" prompt.
- **Uninstall** - `wusa.exe /uninstall /kb:N`, plus `DISM /Remove-Package` for servicing packages `Package_for_*`, which `wusa` usually cannot remove on Windows 10/11.
- **Cleanup** - free up disk space after checking installed updates: remove superseded components from the WinSxS store via `DISM /StartComponentCleanup` (with `/ResetBase` updates become permanent); clean Windows Update caches (`SoftwareDistribution\Download`, Delivery Optimization); delete update files downloaded by this tool (a copy of the `wsusscn2.cab` directory is preserved).
- **Audit log** - every installation is recorded in `install-state.json`.
- **Portability** - runs from any folder; if the script folder is read-only, `%ProgramData%` / `%LOCALAPPDATA%` is used.
- **Elevation control** (since 0.7) - when started with user rights, the tool shows a **startup dialog**: **Yes** - relaunch elevated via UAC (full functionality); **No** - continue without elevation (the download queue and file downloads work; scan, install, uninstall and cleanup are disabled). The **`-NoElevate`** switch skips the dialog and always continues unelevated. The legacy `-AutoElevate` switch is kept for backward compatibility but has no effect.
- **Automatic STA relaunch** - if the host thread is not STA, the script relaunches itself in a separate STA thread for correct WinForms operation.

### Installing downloaded packages

Packages are applied depending on their type:

| Type | Command line | Notes |
|------|--------------|-------|
| `.msu` | `wusa.exe /quiet /norestart` | requires the `wuauserv` service running (no WSUS connectivity needed) |
| `.cab` | `DISM /Add-Package /IgnoreCheck` | preceded by an *Applicable* check; works even with the update agent disabled; non-CBS Office cabs are extracted and their `.msp` packages installed via `msiexec /p` |
| `.msi` | `msiexec /qn /norestart` | - |
| `.exe` | `/q /norestart` for `ndp*`, `ofv*`, `2553065` . probed quiet lines for MSRT `kb890830` . `/q /z` for the rest | MSRT (KB890830) is always installed last - see the note below |

> **MSRT / KB890830 (since 1.0).** The Malicious Software Removal Tool is **always installed last** in the queue: its stub starts slowly (15-20 s per attempt) and its outcome says nothing about the remaining packages. Since MSRT **5.148** the standalone stub **rejects every quiet switch** with Win32 `1639` (`0x80070667`) before extracting anything - the tool treats this outcome as **installed**: the OS handles the MSRT offer itself, and the **next offline scan verifies** it (the update no longer appears in the scan results). For older MSRT generations the quiet lines are still probed in turn. Failed runs get extended diagnostics in the log: file size, version and signature, the state of `%TEMP%\Microsoft\MRTStub` and the tail of `%windir%\debug\mrt.log`.

Installer exit codes:

| Exit code | Meaning |
|-----------|---------|
| `0` | success |
| `3010`, `3017`, `1641` | success - **reboot required** |
| `2359302` | the package is already installed (DISM) |
| `1639` (`0x80070667`) | invalid command line; for MSRT 5.148+ treated as *installed* (see the note above) |

## 📋 Requirements

| Requirement | Details |
|-------------|---------|
| **OS** | Windows 10 / 11 |
| **PowerShell** | Windows PowerShell 5.1 (built into the OS) |
| **Internet** | needed once on the first run to download `wsusscn2.cab` (400-600 MB), unless a local path or network share is specified |
| **Administrator rights** | required for the offline scan, install, uninstall, cleanup and the **Scan + Install** button; downloading files and managing the download queue work without elevation |
| **STA thread** | the script relaunches itself with `-STA` if necessary |

## 🚀 Quick Start

1. Download all files: **Code → Download ZIP**.
2. Extract the archive to any folder.
3. Run `WinManUpdateTool1.cmd` (or execute in PowerShell):

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1
```

On first run, the tool will ask for elevation (unless `-NoElevate` is used) and, if needed, download `wsusscn2.cab`.

## 🛠 Command-line parameters

| Parameter | Description |
|-----------|-------------|
| `-WorkDir <path>` | Working folder (catalog copy, `Updates` subfolder, log, state files). Portable by default: the script folder is used; when it is not writable the tool falls back to `%ProgramData%\WinManUpdateTool1`, then `%LOCALAPPDATA%\WinManUpdateTool1`. |
| `-CatalogPath <path>` | Path to a ready-made `wsusscn2.cab` (e.g. `\\srv\wsus\wsusscn2.cab`); can also be typed in the GUI. Resolution order: the given file → the local copy in the working folder (freshness-checked) → download from go.microsoft.com/fwlink. |
| `-WsusServer <url-or-path>` | Optional download source: `http://<server>[:8530][/Content]` or a UNC path to the WSUS content folder. Empty (default) = Internet CDN. The GUI value is saved to `settings.json` on exit and restored on the next start; an explicit parameter overrides the saved value. |
| `-NoElevate` | Skip the elevation dialog and always run with user rights: the download queue and file downloads work, while the offline scan (writes to HKLM), install, uninstall and cleanup stay disabled. |
| `-AutoElevate` | Legacy switch with no effect, kept for backward compatibility with existing shortcuts. |

## 🕘 Version history

### 1.0 - 12 Dec 2026 (current)

- **Scan + Install is now the primary action** - the button moved to the leftmost position in the toolbar and is highlighted (green background, bold font).
- **Forced reboot** - the reboot confirmation now sends `shutdown /r /f /t 30`: running applications are force-closed, so the reboot cannot hang.
- **MSRT (KB890830) handling reworked** - MSRT is always installed last; the 5.148+ stub's rejection of every quiet switch (Win32 1639) is treated as *installed* and verified by the next offline scan instead of being reported as an error; extended log diagnostics (MRTStub folder, `mrt.log` tail, MSRT result codes per KB891716).
- **Code refactoring** - self-explanatory function/variable names and concise comments; no behavior changes beyond the items above.

### 0.9 - 04 Dec 2026

- **Service menu - Forced upgrade to 22H2** - the **[Service]** button downloads the Windows 10 22H2 Enablement Package (KB5015684, ~0.2 MB) and applies it via `DISM /Add-Package /IgnoreCheck` on Windows 10 21H2 incl. LTSC 2021 (build 19044). Builds 19044 and 19045 share one code base, so the package only flips the version switch (effective after a reboot); `/IgnoreCheck` is needed because the package rules exclude the LTSC editions. A risk warning is shown first; pre-checks cover the build range, the July 2022 LCU (UBR ≥ 1865) and a pending reboot. **[Check / download catalog]** keeps the package prefetched and checksum-verified in `Updates\KB5015684`, so the upgrade is ready to run offline.

### 0.8

- **Scan & Install button** - a one-click action that performs **scan → download → install** in a single pass.
- **Bug fixes** - stability and correctness fixes across scanning, downloading and installation.

### 0.7

- **Download queue** - the offline → online → offline workflow: `download-queue.json` travels with the portable project folder.
- **Unelevated download mode** - the **`-NoElevate`** switch and the startup elevation dialog; the offline scan requires elevation.
- **Force re-download** - re-fetch the whole queue from scratch, overwriting existing files.

## 📖 Usage Examples

**Standard interactive run (asks for elevation if needed):**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1
```

**Run with a local catalog and a WSUS server (single line):**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1 -CatalogPath "\\srv\wsus\wsusscn2.cab" -WsusServer "http://wsus:8530"
```

**Run with a custom local catalog only:**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1 -CatalogPath "D:\wsusscn2.cab"
```

**Online computer: download the queue without administrator rights:**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1 -NoElevate
```

**Using the Scan + Install button (GUI):**

Open the tool with administrator rights, make sure the catalog is available (or let it download `wsusscn2.cab`), then press the green **[Scan + Install]** button - the first one on the toolbar. The tool will scan for missing updates, download any missing files from the configured source, and install them in one pass; if any package requires a reboot, a forced 30-second reboot is offered at the end.

**Offline → online workflow (two computers):**

1. On the **offline** computer: run **[Scan (offline)]**, mark the needed updates, press **[Add checked to queue]**, and close the tool (the queue is saved to `download-queue.json`).
2. Move the whole project folder to a computer **with Internet access**.
3. Start the tool there **without elevation** (answer **No** in the startup dialog or use `-NoElevate`).
4. On the **"Download queue"** tab press **[Download queue]** - the files land in the `Updates` subfolder.
5. Move the `Updates` folder (or the whole project folder) back to the target computer.
6. Run **[Scan (offline)]** again - the downloaded updates are recognized as "files already downloaded" - and **[Install selected]**.

> Note: PowerShell line-continuation backticks are intentionally avoided in the examples above - they confuse some Markdown renderers when the README is copy-pasted as raw text. Keep each command on a single line.

## 📄 License

This project is distributed under the license specified in the [LICENSE](https://github.com/AfanasievAA/WinManUpdateTool1/blob/main/LICENSE) file.

## 📬 Contact

**Author:** Andrew Afanasiev
**Email:** [AfanasievAA@yandex.ru](mailto:AfanasievAA@yandex.ru)

---

<a id="russian"></a>

# WinManUpdateTool1 - Инструмент для ручного офлайн-обновления Windows

![Версия](https://img.shields.io/badge/версия-1.0_12.12.2026-2ea44f) ![PowerShell](https://img.shields.io/badge/PowerShell-5.1-5391FE) ![ОС](https://img.shields.io/badge/Windows-10_/_11-0078D6) ![GUI](https://img.shields.io/badge/GUI-WinForms-00796B)

**WinManUpdateTool1** - это портативный инструмент на PowerShell + WinForms для **поиска, загрузки, установки и удаления обновлений Windows вручную**, без зависимости от работающей службы Windows Update и без обращения к серверам Microsoft Update / WSUS во время сканирования. Сканирование выполняется по локальному каталогу `wsusscn2.cab` через Windows Update Agent API (`ServerSelection = ssOthers`). Файлы обновлений загружаются напрямую с CDN Microsoft (или из локального хранилища WSUS) и устанавливаются локально с помощью `wusa.exe` / `DISM` / `msiexec`.

<p align="center"><img width="1283" height="941" alt="WinMan2" src="https://github.com/user-attachments/assets/15b299bd-2e06-4cdf-9d77-c716c326db9d" /></p>

[English](#english) | **Русский**

**Содержание:** [Возможности](#-возможности) . [Требования](#-требования) . [Быстрый старт](#-быстрый-старт) . [Параметры командной строки](#-параметры-командной-строки) . [История версий](#-история-версий) . [Примеры использования](#-примеры-использования)

## ✨ Возможности

- **Офлайн-сканирование** - поиск недостающих обновлений по локальному `wsusscn2.cab`. Подключение к WSUS или Microsoft Update для самого сканирования не требуется. **Требуются права администратора**: сканирование регистрирует пакет офлайн-сканирования в хранилище службы Windows Update (HKLM), поэтому без повышения прав кнопка сканирования недоступна.
- **Загрузка** - получение файлов обновлений по прямым URL из `DownloadContents` / `BundledUpdates` (Microsoft CDN). Встроенная проверка SHA-1: если файл уже есть на диске и его хеш совпадает с именем, он используется без сетевых запросов; повреждённый файл перезагружается (до 3 попыток) и никогда не остаётся на диске. Для файлов без хеша в имени используется проверка даты на сервере.
- **Очередь загрузки (начиная с 0.7)** - обновления, найденные при офлайн-сканировании, можно добавить в постоянную очередь (вкладка **«Download queue»**). Очередь сохраняется в `download-queue.json` в рабочей папке при каждом изменении и при выходе, поэтому переносится вместе с портативной папкой проекта. На компьютере **с доступом в Интернет** инструмент можно открыть **без прав администратора** и скачать всю очередь одной кнопкой: элементы очереди содержат прямые URL файлов (Microsoft CDN или настроенный источник WSUS), поэтому **ни каталог, ни сканирование там не нужны**. Файлы попадают в те же подпапки `Updates\KB_XXXXXXXX`, что и при локальной загрузке. Скопируйте папку обратно на целевой компьютер, снова запустите **[Scan (offline)]** - загруженные обновления распознаются как «files already downloaded» - и нажмите **[Install selected]**. При загрузке очереди файлы, уже находящиеся в папке `Updates` с совпадающей контрольной суммой SHA-1, повторно не скачиваются; кнопка **[Force re-download]** заново скачивает всю очередь с нуля и перезаписывает существующие копии.
- **Scan + Install (новое в 0.8; главное действие с 1.0)** - крайняя левая кнопка панели, выделенная зелёным: одно нажатие запускает полный цикл **сканирование → загрузка → установка**. Используйте её, когда нужных обновлений ещё нет в папке `Updates` и вы хотите, чтобы инструмент сам скачал их из настроенного источника (Microsoft CDN или WSUS) и сразу установил. Кнопка соблюдает те же правила, что и отдельные шаги: проверка SHA-1, переключение на CDN при отсутствии файла на WSUS, параметры установщиков по типам файлов и обработка кодов выхода. Если часть обновлений уже загружена, скачиваются только недостающие файлы.
- **Сервисное меню (новое в 0.9)** - **принудительный переход на 22H2**: на Windows 10 21H2, включая LTSC 2021 (сборка 19044), кнопка **[Service]** скачивает пакет включения 22H2 (KB5015684, ~0,2 МБ) и применяет его через `DISM /Add-Package /IgnoreCheck`. Сборки 19044 и 19045 имеют общую кодовую базу, поэтому пакет лишь переключает версию (вступает в силу после перезагрузки); `/IgnoreCheck` нужен, потому что правила применимости пакета исключают редакции LTSC. Сначала показывается предупреждение о рисках. Кнопка **[Check / download catalog]** удерживает пакет предзагруженным и проверенным в `Updates\KB5015684`, поэтому переход готов к выполнению офлайн.
- **Режим загрузки из WSUS (опционально)** - можно указать локальный WSUS-сервер (HTTP или UNC), и инструмент будет забирать файлы из его хранилища `WSUSContent`. Если файл на WSUS отсутствует, автоматически происходит переключение на CDN Microsoft.
- **Обработка перезагрузки (улучшено в 1.0)** - если установка завершилась кодом «требуется перезагрузка», инструмент спрашивает: *«Перезагрузить компьютер сейчас (через 30 секунд)?»* - и при подтверждении отправляет `shutdown /r /f /t 30`: работающие приложения закрываются принудительно, поэтому перезагрузка не зависает на запросе закрытия приложений.
- **Удаление** - `wusa.exe /uninstall /kb:N`, а также `DISM /Remove-Package` для служебных пакетов `Package_for_*`, которые `wusa` обычно не может удалить в Windows 10/11.
- **Очистка (Cleanup)** - освобождение дискового пространства после проверки установленных обновлений: удаление заменённых компонентов из хранилища WinSxS через `DISM /StartComponentCleanup` (с `/ResetBase` обновления становятся постоянными); очистка кешей Windows Update (`SoftwareDistribution\Download`, Delivery Optimization); удаление файлов обновлений, загруженных этим инструментом (копия каталога `wsusscn2.cab` сохраняется).
- **Журнал аудита** - каждая установка добавляется в `install-state.json`.
- **Портативность** - работает из любой папки; если папка скрипта доступна только для чтения, используются `%ProgramData%` / `%LOCALAPPDATA%`.
- **Управление повышением прав (начиная с 0.7)** - при запуске от имени пользователя инструмент показывает **диалог**: **Yes** - перезапуститься с повышением прав через UAC (полный функционал); **No** - продолжить без повышения прав (очередь загрузки и скачивание файлов работают; сканирование, установка, удаление и очистка отключены). Параметр **`-NoElevate`** пропускает диалог и всегда продолжает без повышения прав. Устаревший параметр `-AutoElevate` оставлен для обратной совместимости, но не действует.
- **Автоматический перезапуск в STA** - если хост-поток не STA, скрипт перезапускается в отдельном STA-потоке для корректной работы WinForms.

### Установка скачанных пакетов

Пакеты применяются в зависимости от типа файла:

| Тип | Командная строка | Примечания |
|-----|------------------|------------|
| `.msu` | `wusa.exe /quiet /norestart` | требуется запущенная служба `wuauserv` (подключение к WSUS не нужно) |
| `.cab` | `DISM /Add-Package /IgnoreCheck` | перед установкой выполняется проверка *Applicable*; работает даже при отключённом агенте обновления; не-CBS Office CAB-файлы распаковываются, и их `.msp`-пакеты устанавливаются через `msiexec /p` |
| `.msi` | `msiexec /qn /norestart` | - |
| `.exe` | `/q /norestart` для `ndp*`, `ofv*`, `2553065` . перебор тихих ключей для MSRT `kb890830` . `/q /z` для остальных | MSRT (KB890830) всегда ставится последней - см. примечание ниже |

> **MSRT / KB890830 (с 1.0).** Инструмент удаления вредоносных программ всегда ставится **в последнюю очередь**: его заглушка запускается медленно (15-20 с на попытку), и её результат ничего не говорит об остальных пакетах. Начиная с MSRT **5.148** автономная заглушка **отклоняет все тихие ключи** с кодом Win32 `1639` (`0x80070667`) ещё до распаковки - инструмент трактует такой исход как **установлено**: ОС сама обрабатывает предложение MSRT, и **следующее офлайн-сканирование это подтверждает** (обновление больше не появляется в результатах сканирования). Для старых поколений MSRT тихие ключи по-прежнему перебираются по очереди. При неудаче в журнал пишется расширенная диагностика: размер, версия и подпись файла, состояние папки `%TEMP%\Microsoft\MRTStub` и хвост `%windir%\debug\mrt.log`.

Коды выхода установщика:

| Код выхода | Значение |
|------------|----------|
| `0` | успех |
| `3010`, `3017`, `1641` | успех - **требуется перезагрузка** |
| `2359302` | пакет уже установлен (DISM) |
| `1639` (`0x80070667`) | недопустимая командная строка; для MSRT 5.148+ трактуется как *установлено* (см. примечание выше) |

## 📋 Требования

| Требование | Детали |
|------------|--------|
| **ОС** | Windows 10 / 11 |
| **PowerShell** | Windows PowerShell 5.1 (встроен в ОС) |
| **Интернет** | нужен один раз при первом запуске для загрузки `wsusscn2.cab` (400-600 МБ), если не указан локальный путь или сетевая папка |
| **Права администратора** | нужны для офлайн-сканирования, установки, удаления, очистки и кнопки **Scan + Install**; загрузка файлов и работа с очередью загрузки доступны без повышения прав |
| **STA-поток** | скрипт сам перезапускается с `-STA`, если это необходимо |

## 🚀 Быстрый старт

1. Скачайте все файлы: **Code → Download ZIP**.
2. Распакуйте архив в любую папку.
3. Запустите `WinManUpdateTool1.cmd` (или выполните в PowerShell):

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1
```

При первом запуске инструмент запросит повышение прав (если не указан `-NoElevate`) и при необходимости загрузит `wsusscn2.cab`.

## 🛠 Параметры командной строки

| Параметр | Описание |
|----------|----------|
| `-WorkDir <путь>` | Рабочая папка (копия каталога, подпапка `Updates`, журнал, файлы состояния). Портативность по умолчанию: используется папка скрипта; если она недоступна для записи - `%ProgramData%\WinManUpdateTool1`, затем `%LOCALAPPDATA%\WinManUpdateTool1`. |
| `-CatalogPath <путь>` | Путь к готовому `wsusscn2.cab` (например, `\\srv\wsus\wsusscn2.cab`); можно также указать в GUI. Порядок разрешения: указанный файл → локальная копия в рабочей папке (проверяется свежесть) → загрузка с go.microsoft.com/fwlink. |
| `-WsusServer <url-или-путь>` | Опциональный источник загрузки: `http://<сервер>[:8530][/Content]` или UNC-путь к папке содержимого WSUS. Пусто (по умолчанию) = CDN Microsoft. Значение из GUI сохраняется в `settings.json` при выходе и восстанавливается при следующем запуске; явный параметр имеет приоритет над сохранённым. |
| `-NoElevate` | Пропустить диалог повышения прав и всегда работать с правами пользователя: очередь загрузки и скачивание файлов работают, а офлайн-сканирование (запись в HKLM), установка, удаление и очистка отключены. |
| `-AutoElevate` | Устаревший параметр без действия, оставлен для совместимости с существующими ярлыками. |

## 🕘 История версий

### 1.0 - 12 декабря 2026 (текущая)

- **Scan + Install - главное действие** - кнопка перемещена на крайнюю левую позицию панели инструментов и выделена (зелёный фон, жирный шрифт).
- **Принудительная перезагрузка** - подтверждение перезагрузки теперь отправляет `shutdown /r /f /t 30`: работающие приложения закрываются принудительно, поэтому перезагрузка не зависает.
- **Переработана обработка MSRT (KB890830)** - MSRT всегда ставится последней; отказ заглушки 5.148+ от всех тихих ключей (Win32 1639) трактуется как *«установлено»* и подтверждается следующим офлайн-сканированием вместо статуса «установлено с ошибкой»; расширенная диагностика в журнале (папка MRTStub, хвост `mrt.log`, коды результатов MSRT по KB891716).
- **Рефакторинг кода** - самопонятные имена функций и переменных, лаконичные комментарии; изменения поведения ограничены пунктами выше.

### 0.9 - 4 декабря 2026

- **Сервисное меню - принудительный переход на 22H2** - кнопка **[Service]** скачивает пакет включения Windows 10 22H2 (KB5015684, ~0,2 МБ) и применяет его через `DISM /Add-Package /IgnoreCheck` на Windows 10 21H2, включая LTSC 2021 (сборка 19044). Сборки 19044 и 19045 имеют общую кодовую базу, поэтому пакет лишь переключает версию (вступает в силу после перезагрузки); `/IgnoreCheck` нужен, потому что правила применимости пакета исключают редакции LTSC. Сначала показывается предупреждение о рисках; предварительные проверки охватывают диапазон сборок, июльский накопительный пакет 2022 года (UBR ≥ 1865) и ожидающуюся перезагрузку. **[Check / download catalog]** предзагружает пакет и проверяет его контрольную сумму в `Updates\KB5015684`, поэтому переход готов к выполнению офлайн.

### 0.8

- **Кнопка Scan & Install** - одно действие, выполняющее **сканирование → загрузку → установку** за один проход.
- **Исправления ошибок** - исправления стабильности и корректности в сканировании, загрузке и установке.

### 0.7

- **Очередь загрузки** - сценарий «офлайн → онлайн → офлайн»: `download-queue.json` переносится вместе с портативной папкой проекта.
- **Режим загрузки без повышения прав** - параметр **`-NoElevate`** и диалог повышения прав при старте; офлайн-сканирование требует повышения прав.
- **Force re-download** - повторная загрузка всей очереди с нуля с перезаписью существующих файлов.

## 📖 Примеры использования

**Обычный интерактивный запуск (при необходимости запросит повышение прав):**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1
```

**Запуск с локальным каталогом и WSUS-сервером (одной строкой):**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1 -CatalogPath "\\srv\wsus\wsusscn2.cab" -WsusServer "http://wsus:8530"
```

**Запуск только с локальным каталогом:**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1 -CatalogPath "D:\wsusscn2.cab"
```

**Онлайн-компьютер: скачать очередь без прав администратора:**

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -STA -File .\WinManUpdateTool1.ps1 -NoElevate
```

**Использование кнопки Scan + Install (GUI):**

Откройте инструмент с правами администратора, убедитесь, что каталог доступен (или дайте инструменту скачать `wsusscn2.cab`), и нажмите зелёную кнопку **[Scan + Install]** - первую слева на панели. Инструмент выполнит сканирование, скачает недостающие файлы из настроенного источника и установит их за один проход; если какой-то пакет потребует перезагрузку, в конце будет предложена принудительная перезагрузка через 30 секунд.

**Сценарий «офлайн → онлайн» (два компьютера):**

1. На **офлайн**-компьютере: запустите **[Scan (offline)]**, отметьте нужные обновления, нажмите **[Add checked to queue]** и закройте инструмент (очередь сохранится в `download-queue.json`).
2. Перенесите всю папку проекта на компьютер **с доступом в Интернет**.
3. Запустите там инструмент **без повышения прав** (ответьте **No** в диалоге или используйте `-NoElevate`).
4. На вкладке **«Download queue»** нажмите **[Download queue]** - файлы попадут в подпапку `Updates`.
5. Верните папку `Updates` (или всю папку проекта) на целевой компьютер.
6. Снова запустите **[Scan (offline)]** - загруженные обновления распознаются как «files already downloaded» - и нажмите **[Install selected]**.

> Примечание: в примерах выше намеренно не используются переносы строк через обратный апостроф PowerShell - они ломают отображение блока при копировании README как обычного текста. Держите каждую команду в одну строку.

## 📄 Лицензия

Проект распространяется под лицензией, указанной в файле [LICENSE](https://github.com/AfanasievAA/WinManUpdateTool1/blob/main/LICENSE).

## 📬 Контакты

**Автор:** Andrew Afanasiev
**Email:** [AfanasievAA@yandex.ru](mailto:AfanasievAA@yandex.ru)
