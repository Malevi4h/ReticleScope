# ReticleScope

[Русский](#русский) | [English](#english)

**Скачать / Download:** [Последний релиз (ReticleScope.exe)](https://github.com/Malevi4h/ReticleScope/releases/latest)

---

## Русский

**ReticleScope** - лёгкое автономное приложение для Windows (один файл `ReticleScope.exe`, без установки и сторонних DLL), объединяющее настраиваемый игровой оверлей прицела и оптическую экранную лупу (Scope).

Программа работает локально без аккаунтов, Steam Workshop, телеметрии и лишних сетевых сервисов. Единственное обращение к сети - ручная проверка и установка обновлений из GitHub Releases по кнопке **«Обновить»** в боковом меню.

### Основные возможности

- **Один автономный `.exe` файл** - запускается из любой папки на Windows 10/11 без установки и без внешних DLL.
- **Редактор прицелов со слоями:**
  - 18 встроенных пресетов, полностью разбитых на редактируемые слои (с поддержкой перетаскивания мышью);
  - линии, точки, круги, прямоугольники, треугольники, шевроны, скобки, настраиваемый пунктир, текст, изображения и пиксельная кисть;
  - встроенный слой **дальномера (Rangefinder)** для калибровки меток дистанции;
  - анимации при стрельбе, прицеливании, перезарядке и **эффект пути по точкам (Motion Path)** с плавными кривыми;
  - **режим фонового скриншота 1:1** - захват экрана сразу или с задержкой 3 сек для игры, загрузка файла или вставка через `Ctrl+V` прямо на холст.
- **Оптическая лупа (Scope):**
  - увеличение области экрана в реальном времени (DXGI / CPU-RAM захват) с защитой от рекурсии;
  - ограничители минимального и максимального зума, масштабирование колёсиком мыши и фильтр чёткости (CAS);
  - настраиваемые формы, размытие краёв, виньетка, настраиваемые зарубки (mil-ticks) и отдельный редактор произвольной формы маски;
  - **изменение DPI / чувствительности мыши при прицеливании** с включением по кнопке и горячей клавише;
  - аварийный сброс удержанием `Esc`.
- **Профили игр и горячие клавиши:**
  - привязка отдельных профилей и прицелов к играм с настройкой действий при прицеливании (ADS);
  - поддержка любых сочетаний клавиш клавиатуры, мыши и геймпада (XInput), плюс 5 слотов быстрого переключения;
  - звуки интерфейса с настройкой громкости и отключения;
  - переключение языка интерфейса (`RU` / `EN`) и импорт/экспорт прицелов через код или JSON.

### Быстрый старт

1. Скачайте `ReticleScope.exe` со страницы [Releases](https://github.com/Malevi4h/ReticleScope/releases/latest).
2. Запустите файл - программа готова к работе.
3. Для проверки новых версий нажмите кнопку **«Обновить»** в левом меню над номером версии.

---

## English

**ReticleScope** - a lightweight standalone Windows desktop utility (single `ReticleScope.exe` file, no installer and no external DLLs) combining a customizable crosshair overlay and a real-time optical screen magnifier (Scope).

The app runs locally with no accounts, no Steam Workshop, no telemetry, and no background network services. The only network request is manual update checking and installation from GitHub Releases via the **Check Updates** button in the sidebar.

### Key Features

- **Single standalone `.exe`** - run from any folder on Windows 10/11 with zero installation and zero external DLL files.
- **Layered Crosshair Studio:**
  - 18 built-in presets decomposed into editable, drag-and-drop layers;
  - lines, dots, circles, rectangles, triangles, chevrons, brackets, custom dash patterns, text, images, and a pixel-art brush;
  - dedicated **Rangefinder** layer for distance calibration brackets;
  - fire, ADS, and reload animations plus a **Motion Path** waypoint editor with smooth curves;
  - **1:1 Screenshot Backdrop mode** - instant or 3-second delayed capture for games, image file loading, or clipboard paste (`Ctrl+V`) directly onto the canvas.
- **Optical Scope Magnifier:**
  - real-time screen zoom (DXGI / CPU-RAM capture) with recursion protection;
  - min/max zoom limiters, mouse wheel zoom, and a CAS clarity sharpening filter;
  - custom lens shapes, edge blur, vignette, configurable mil-ticks, and a standalone freehand mask editor;
  - **Aim Mouse DPI scaling** with toggle and hotkey support;
  - hold-`Esc` emergency reset safeguard.
- **Game Profiles & Controls:**
  - link dedicated user profiles and crosshairs to games with configurable ADS actions;
  - arbitrary keyboard, mouse, and gamepad (XInput) chord bindings plus 5 quick-switch slots;
  - optional UI sound effects with volume control;
  - Russian and English UI (`RU` / `EN`), plus offline share codes and JSON import/export.

### Quick Start

1. Download `ReticleScope.exe` from the [Releases](https://github.com/Malevi4h/ReticleScope/releases/latest) page.
2. Run the executable - no installation needed.
3. Click **Check Updates** in the sidebar above the version number whenever you want to check for a new release.
