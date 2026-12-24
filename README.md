# SkyForge Video Studio — Полное руководство для LLM и разработчиков (v2, исправленное)

> **Назначение файла:** Архитектура, API и правила генерации процедурных MP4-видео (со звуком и без) на языке **SkyForge** (`.skf`) с использованием `Pillow` (`PIL`) и `PyAV` (`av`), а также правила безопасной сборки Tkinter-GUI и упаковки в `.exe`.
>
> ⚠️ **Если вы — LLM, следуйте этим правилам строго:** они устраняют типовые `AttributeError`, `TypeError`, `NameError` и `SyntaxError` при работе с мостом SkyForge → Python.

---

## 📑 Содержание

1. [Системные требования и команды](#1-системные-требования-и-команды)
2. [Критические правила моста SkyForge → Python](#2-критические-правила-моста-skyforge--python)
3. [Справочник по рисованию кадра (ImageDraw)](#3-справочник-по-рисованию-кадра-imagedraw)
4. [Эталонный генератор MP4 (с опциональным MP3)](#4-эталонный-генератор-mp4-с-опциональным-mp3)
5. [GUI на Tkinter в SkyForge (рабочая архитектура)](#5-gui-на-tkinter-в-skyforge-рабочая-архитектура)
6. [Сборка GUI в .exe](#6-сборка-gui-в-exe)
7. [Чек-лист для ИИ перед выдачей кода](#7-чек-лист-для-ии-перед-выдачей-кода)

---

## 1. Системные требования и команды

### Зависимости Python-окружения

| Пакет | Назначение |
|-------|-----------|
| `skyforge-lang` | Интерпретатор `SkyForge` |
| `Pillow` | Отрисовка кадров |
| `av` (`PyAV`) | Кодирование H.264 + AAC в MP4 |

### Установка и запуск

```bash
pip install skyforge-lang Pillow av
```

```bash
SkyForge run app.skf
SkyForge install exe
```

### ⚙️ Режимы запуска

| Режим | Когда использовать |
|-------|-------------------|
| `--fast` | Быстрые чисто-вычислительные скрипты |
| Обычный | GUI на Tkinter, динамический `exec`, классы/декораторы/async/веб, видео-рендер с PIL/av |

---

## 2. Критические правила моста SkyForge → Python

### Правило №1: Импорт подмодулей PIL

`подключить_питон("...")` в SkyForge возвращает корневой модуль (как `подключить_питон("os.path")` возвращает `os`).

Поэтому сначала подгрузи каждый подмодуль, затем бери атрибуты из корня `PIL`:

```skyforge
пусть PIL = подключить_питон("PIL.Image")
пусть _ = подключить_питон("PIL.ImageDraw")
пусть __ = подключить_питон("PIL.ImageFont")

пусть Image = PIL.Image
пусть ImageDraw = PIL.ImageDraw
пусть ImageFont = PIL.ImageFont
```

❌ Нельзя делать `пусть PIL = подключить_питон("PIL")` и сразу `PIL.Image`, если подмодуль не был загружен — получишь `AttributeError: module PIL has no attribute Image`.

### Правило №2: Используй av, а не imageio

Не используй `imageio.get_writer(...)` с pyav-бэкендом (падает с `TypeError: expected bytes, NoneType found`). Работай с `av` напрямую:

```skyforge
пусть av = подключить_питон("av")

пусть container = av.open("output.mp4", mode = "w")
пусть stream = container.add_stream("libx264", rate = 30)
stream.width = 1280
stream.height = 720
stream.pix_fmt = "yuv420p"
```

### Правило №3: Координаты и размеры — только `кортеж(...)`

Pillow требует Python-кортежи, а не списки:

```skyforge
// Правильно:
пусть холст = Image.new("RGB", кортеж(1280, 720), "#0d1117")
кисть.line([кортеж(0, 0), кортеж(100, 100)], fill = "#ffffff", width = 2)

// Неправильно:
// Image.new("RGB", [1280, 720], "#0d1117")
```

### Правило №4: Кириллица и шрифты

`ImageFont.load_default()` не поддерживает кириллицу (будет тофу). Загружай TTF один раз до цикла рендера:

```skyforge
пусть шрифт = ImageFont.truetype("C:/Windows/Fonts/arialbd.ttf", 36)
// Альтернативы: "C:/Windows/Fonts/segoeuib.ttf", "C:/Windows/Fonts/consolab.ttf"
```

Для переносимости оборачивай загрузку в `попробовать` / `поймать` с fallback на `ImageFont.load_default()`.

### Правило №5: `выполнить()` — это shell, а не Python exec

`выполнить(cmd)` в SkyForge запускает команду ОС (аналог `os.system`).

Для исполнения Python-кода используй `подключить_питон("builtins").exec`.

Важно: просто `_builtins.exec(code)` в SkyForge кладёт имена во временный локальный скоуп, из-за чего вложенные функции падают с `NameError` (`tk is not defined`, `mp3_path is not defined`). Создавай настоящий модуль:

```skyforge
пусть _builtins = подключить_питон("builtins")

пусть _py = """
import types, builtins as _b
mod = types.ModuleType("app_mod")
mod.__dict__["__builtins__"] = _b
code = chr(10).join([
    "import tkinter as tk",
    "def f():",
    "    return tk.Tk()",
    "f()"
])
exec(code, mod.__dict__)
"""

_builtins.exec(_py)
```

Для запуска пользовательского SkyForge-скрипта из GUI не используй Python exec — сохраняй `.skf` во временный файл и запускай подпроцесс:

```python
subprocess.Popen([sys.executable, "-m", "skyforge.cli", "run", temp_path], ...)
```

### Правило №6: Интерполяция `{...}` в SkyForge ломает встроенный Python-код

SkyForge интерполирует `{выражение}` в любых строках, включая `"""..."""`. Поэтому:

- `state = {"mp3_path": ""}` → SkyForge попытается вычислить `mp3_path` → `NameError`.
- `f"..."` в Python-строке → `SyntaxError`/`NameError`.

**Запрещено внутри строк, передаваемых в Python:**

- фигурные скобки `{ ... }` (словари, set-литералы, f-строки, блоки в f-строках);
- экранирование `{{` / `}}` не описано в документации SkyForge — не полагайся на него.

**Как писать безопасно:**

- Словари → `dict(ключ="значение")`.
- Форматирование строк → конкатенация + `str(...)` +.
- Фигурные скобки для генерируемого SkyForge-кода → `chr(123)` и `chr(125)`.
- Кавычки → `chr(34)` (двойная) и `chr(39)` (одинарная).
- Перевод строки → `chr(10)` + `.join([...])`.

### Правило №7: Вложенные тройные кавычки и экранирование

В SkyForge нельзя надёжно вкладывать `"""` внутрь `"""..."""`, а экранирование `\"\"\"` / `\'\'\'` может разваливаться (`SyntaxError: unterminated triple-quoted string literal`).

Правильный паттерн для больших Python-блоков — `chr(10).join([...])` из однострочных строк:

```skyforge
пусть _python_code = """
import types, builtins as _b
mod = types.ModuleType("_app")
mod.__dict__["__builtins__"] = _b
code = chr(10).join([
    'import math',
    'x = 1 + 1',
    'print(x)'
])
exec(code, mod.__dict__)
"""

_builtins.exec(_python_code)
```

### Правило №8: SkyForge Function — не Python-callable и не индексируется

Внутренние объекты SkyForge нельзя напрямую отдавать в Tkinter/Python:

- `tk.Button(command = моя_skyforge_функция)` → клик не срабатывает или `TypeError: 'Function' object is not callable` (даже через Python-лямбду-обёртку).
- `_ns = _builtins.eval("{}")` или `_builtins.dict()` при возврате в SkyForge может стать `Function` → `TypeError: 'function' object is not subscriptable`.

**Вывод:** весь GUI, все callback-и (`command`, `bind`, меню) и общее состояние (`state`, словари) должны жить целиком внутри Python-модуля, созданного через `types.ModuleType` + `exec`. Не передавай SkyForge-функции и не индексируй возвращённые из Python словари в SkyForge-коде.

### Правило №9: Цвета и HEX в SkyForge

Функции `шестнадцатеричный(n, 2)` не существует — будет `NameError: Переменная 'шестнадцатеричный' не определена`.

Правильно использовать методы чисел/строк:

```skyforge
пусть r = целое(13 + 30 * синус(время * 0.8)).ограничить(0, 255)
пусть g = целое(17 + 30 * синус(время * 0.8 + 2.1)).ограничить(0, 255)
пусть b = целое(23 + 40 * синус(время * 0.8 + 4.2)).ограничить(0, 255)

пусть фон = "#" +
    r.шестнадцатеричное().заполнить_слева(2, "0") +
    g.шестнадцатеричное().заполнить_слева(2, "0") +
    b.шестнадцатеричное().заполнить_слева(2, "0")
```

Почему так:

- `.ограничить(0, 255)` защищает от отрицательных/переполненных значений;
- `.шестнадцатеричное()` даёт `"5"` вместо `"05"`;
- `.заполнить_слева(2, "0")` добивает до двух символов.

---

## 3. Справочник по рисованию кадра (ImageDraw)

Внутри цикла рендера на `кисть = ImageDraw.Draw(холст)`:

| Примитив | Вызов |
|----------|-------|
| **Линия** | `кисть.line([кортеж(x1, y1), кортеж(x2, y2)], fill = "#HEX", width = 2)` |
| **Прямоугольник** | `кисть.rectangle([кортеж(x1, y1), кортеж(x2, y2)], fill = "#HEX", outline = "#HEX", width = 2)` |
| **Скруглённый прямоугольник** | `кисть.rounded_rectangle([кортеж(x1, y1), кортеж(x2, y2)], radius = 20, fill = "#HEX", outline = "#HEX", width = 3)` |
| **Круг / Эллипс** | `кисть.ellipse([кортеж(x1, y1), кортеж(x2, y2)], fill = "#HEX", outline = "#HEX", width = 2)` |
| **Многоугольник** | `кисть.polygon([кортеж(x1, y1), кортеж(x2, y2), кортеж(x3, y3)], fill = "#HEX")` |
| **Текст по центру** | `кисть.text(кортеж(cx, cy), "Текст", fill = "#ffffff", font = шрифт, anchor = "mm")` |

---

## 4. Эталонный генератор MP4 (с опциональным MP3)

```skyforge
// generator.skf — Эталонный генератор видео на SkyForge

пусть PIL = подключить_питон("PIL.Image")
пусть _ = подключить_питон("PIL.ImageDraw")
пусть __ = подключить_питон("PIL.ImageFont")

пусть Image = PIL.Image
пусть ImageDraw = PIL.ImageDraw
пусть ImageFont = PIL.ImageFont
пусть av = подключить_питон("av")

пусть ШИРИНА = 1280
пусть ВЫСОТА = 720
пусть FPS = 30
пусть СЕКУНДЫ = 5
пусть ВСЕГО_КАДРОВ = FPS * СЕКУНДЫ
пусть ВЫХОДНОЙ_ФАЙЛ = "output.mp4"
пусть АУДИО_ФАЙЛ = "" // путь к .mp3 или ""

пусть шрифт = ImageFont.truetype("C:/Windows/Fonts/arialbd.ttf", 40)

пусть частицы = []
для i от 0 до 40 {
    частицы.добавить_в_конец({
        "x": случайное_целое(0, ШИРИНА),
        "y": случайное_целое(0, ВЫСОТА),
        "r": случайное_целое(4, 16),
        "vx": случайное_дробное(-3.0, 3.0),
        "vy": случайное_дробное(-2.0, -0.5),
        "цвет": выбрать(["#00f2fe", "#4facfe", "#a18cd1", "#fbc2eb"])
    })
}

пусть container = av.open(ВЫХОДНОЙ_ФАЙЛ, mode = "w")
пусть v_stream = container.add_stream("libx264", rate = FPS)
v_stream.width = ШИРИНА
v_stream.height = ВЫСОТА
v_stream.pix_fmt = "yuv420p"

пусть in_audio = ничего
пусть a_stream = ничего
если АУДИО_ФАЙЛ != "" {
    in_audio = av.open(АУДИО_ФАЙЛ)
    a_stream = container.add_stream("aac", rate = in_audio.streams.audio[0].rate)
}

для кадр от 0 до ВСЕГО_КАДРОВ {
    пусть прогресс = кадр / ВСЕГО_КАДРОВ
    пусть время = кадр / FPS

    пусть холст = Image.new("RGB", кортеж(ШИРИНА, ВЫСОТА), "#0d1117")
    пусть кисть = ImageDraw.Draw(холст)

    пусть сдвиг = целое((время * 40) % 60)
    для x от сдвиг до ШИРИНА шаг 60 {
        кисть.line([кортеж(x, 0), кортеж(x, ВЫСОТА)], fill = "#161b22", width = 1)
    }
    для y от сдвиг до ВЫСОТА шаг 60 {
        кисть.line([кортеж(0, y), кортеж(ШИРИНА, y)], fill = "#161b22", width = 1)
    }

    для ч в частицы {
        ч["x"] = (ч["x"] + ч["vx"]) % ШИРИНА
        ч["y"] = (ч["y"] + ч["vy"]) % ВЫСОТА
        кисть.ellipse(
            [кортеж(целое(ч["x"] - ч["r"]), целое(ч["y"] - ч["r"])),
             кортеж(целое(ч["x"] + ч["r"]), целое(ч["y"] + ч["r"]))],
            outline = ч["цвет"],
            width = 2
        )
    }

    пусть пульс = синус(время * 6) * 15
    пусть cx = ШИРИНА / 2
    пусть cy = ВЫСОТА / 2
    кисть.rounded_rectangle(
        [кортеж(целое(cx - 340 - пульс), целое(cy - 90 - пульс / 2)),
         кортеж(целое(cx + 340 + пульс), целое(cy + 90 + пульс / 2))],
        radius = 25,
        fill = "#161b22",
        outline = "#58a6ff",
        width = 4
    )

    пусть фраза = "СДЕЛАНО НА SKYFORGE"
    пусть символов = целое(мин(фраза.длина(), (время * 15) + 1))
    кисть.text(
        кортеж(целое(cx), целое(cy)),
        фраза.первые(символов),
        fill = "#ffffff",
        font = шрифт,
        anchor = "mm"
    )

    кисть.rectangle(
        [кортеж(0, ВЫСОТА - 12), кортеж(целое(ШИРИНА * прогресс), ВЫСОТА)],
        fill = "#2ea043"
    )

    пусть frame = av.VideoFrame.from_image(холст)
    для packet в v_stream.encode(frame) {
        container.mux(packet)
    }
}

для packet в v_stream.encode() {
    container.mux(packet)
}

если in_audio != ничего {
    для frame в in_audio.decode(audio = 0) {
        если frame.time != ничего и frame.time > СЕКУНДЫ {
            прервать
        }
        frame.pts = ничего
        для packet в a_stream.encode(frame) {
            container.mux(packet)
        }
    }
    для packet в a_stream.encode() {
        container.mux(packet)
    }
    in_audio.close()
}

container.close()
лог(зелёный("Видео готово: {ВЫХОДНОЙ_ФАЙЛ}"))
```

---

## 5. GUI на Tkinter в SkyForge (рабочая архитектура)

Так как SkyForge-функции не являются Python-callable, а `exec` вне модуля теряет скоуп, **весь GUI пишется на чистом Python внутри `types.ModuleType`**, запускаемого через `builtins.exec`. Код собирается через `chr(10).join([...])` без `{}` и без вложенных `"""`.

### 5.1. Режимы работы редактора

| Режим | Условие | Действие GUI |
|-------|---------|--------------|
| **Полный скрипт** | Содержит `container`/`av.open` или `для кадр` | Сохраняет текст в `.skf` и запускает через `subprocess.Popen([sys.executable, "-m", "skyforge.cli", "run", tmp])` |
| **Шаблон рисования** | Только `кисть...` | Оборачивает пользовательский код в сгенерированный SkyForge-скрипт (создание `container`, цикл кадров, MP3, `container.close()`) и также запускает через `subprocess` |

### 5.2. Почему subprocess, а не Python exec

Код в редакторе — **SkyForge** (`пусть`, `для ... от ... до`, `кортеж`, `синус`), а не Python. Python `exec` даст `SyntaxError: invalid syntax (<string>, line 1)`. Поэтому только временный `.skf` + `SkyForge run`.

### 5.3. Хоткеи и ПКМ-меню

Их обработчики тоже должны быть Python-функциями (`lambda` или вложенные `def`), возвращающими `"break"` для `bind("<Control-KeyPress>", ...)`.

### 5.4. Передача MP3

`filedialog.askopenfilename(...)` сохраняет путь в Python-словарь `state["mp3_path"]`. При генерации обёртки путь подставляется в `av.open(...)` и `a_stream`.

---

## 6. Сборка GUI в .exe

```skyforge
пусть exe = подтянуть "skyforge-exe"

пусть итог = exe.собрать("видео_студия.skf", {
    "имя": "SkyForgeVideoStudio",
    "один_файл": истина,
    "без_консоли": истина,
    "быстрый_режим": ложь,
    "скрытые_импорты": [
        "PIL",
        "PIL.Image",
        "PIL.ImageDraw",
        "PIL.ImageFont",
        "av",
        "tkinter",
        "tkinter.filedialog",
        "tkinter.messagebox",
        "skyforge"
    ],
    "собрать_пакеты": [
        "PIL",
        "av",
        "skyforge"
    ]
})

лог("Результат сборки:", итог)
```

**Важно:**

- `быстрый_режим = ложь` для Tkinter/динамического exec.
- В собранном `.exe` вызов `SkyForge run` может отсутствовать в PATH — внутри GUI запускай `[sys.executable, "-m", "skyforge.cli", "run", path]` (или явный путь к интерпретатору).
- Для `av` нужны нативные DLL/so FFmpeg — `--collect-all av` обязателен.

---

## 7. Чек-лист для ИИ перед выдачей кода

- [ ] **PIL:** сначала три вызова `подключить_питон("PIL.Image")`, `PIL.ImageDraw`, `PIL.ImageFont`, потом `PIL.Image` и т.д.
- [ ] **Координаты:** все пары точек и размеры — через `кортеж(...)`; числа — через `целое(...)` где нужно.
- [ ] **Шрифт:** загружать `.ttf` до цикла; для кириллицы обязательно `arialbd.ttf`/`segoeuib.ttf`; fallback в `попробовать`.
- [ ] **HEX-цвета из динамики:** `.ограничить(0, 255)` + `.шестнадцатеричное().заполнить_слева(2, "0")`; никакого `шестнадцатеричный()`.
- [ ] **Конец рендера:** `v_stream.encode()` (flush) → при наличии аудио декодировать до `frame.time > СЕКУНДЫ`, `frame.pts = ничего`, flush `a_stream` → `container.close()`.
- [ ] **Tkinter:** никогда не передавать SkyForge функцию в `command`/`bind`; все callback-и и state — внутри Python-модуля (`ModuleType` + `exec`).
- [ ] **Встроенный Python-код:** без `{}` (используй `dict(...)`, `+`, `chr(123/125)`), без вложенных `"""`, собирать через `chr(10).join([...])`.
- [ ] **Запуск `.skf` из GUI:** только через временный файл + `subprocess` с `sys.executable -m skyforge.cli run`.
- [ ] **Не использовать `выполнить()` для Python-кода:** это shell; для Python — `builtins.exec`.
- [ ] **Не индексировать `_builtins.eval("{}")`/`dict()` в SkyForge:** обёртка станет `Function` → not subscriptable; всё состояние держать в Python-модуле.

---

*Конец руководства.*
