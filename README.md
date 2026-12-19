# 🌈 Pyux — Python Utility Experience

<p align="center">
  <strong>Build. Play. Automate.</strong><br>
  Python projelerinde terminal araçlarını, metin biçimlendirmeyi, sistem bilgilerini ve yardımcı sistemleri tek pakette bir araya getir.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.2.1-8b5cf6">
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-3776AB">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-22c55e">
</p>

<p align="center">
  <a href="#english">🇬🇧 English</a> · <a href="#türkçe">🇹🇷 Türkçe</a>
</p>

---

<a id="english"></a>
# 🇬🇧 English

## ✨ What is Pyux?

**Pyux (Python Utility Experience)** is a Python utility toolkit focused on developer experience. It brings together practical terminal helpers, text formatting, ANSI colors, system inspection, JSON-based configuration, custom-function discovery, help tools, and audio features behind a single import:

```python
import pyux
```

Pyux is intended to reduce repetitive helper code and make command-line applications easier to build and customize. It is a collection of utilities—not a replacement for Python itself or for dedicated frameworks.

> 📌 **Documentation target:** this README describes the `1.2.1` wheel and its included code. The wheel metadata requires **Python 3.10 or newer**.

## 🚀 Feature overview

| Area | What it provides |
|---|---|
| 🖥️ Terminal | Clear screen, fast printing, character-by-character printing |
| 🌈 ANSI colors | Single-color text, rainbow text, color capability detection and a 256-color palette |
| 🧱 Text graphics | FIGlet banners, separators, ASCII boxes and text reversal |
| 📐 Text layout | Center, left and right alignment, wrapping and scrolling marquee |
| ⏳ Progress & time | Three progress-bar styles, date, time and a live clock |
| 🧠 System information | Platform, Python, memory, CPU, disk and environment details |
| ⚙️ Configuration | Persistent JSON configuration with validation and environment overrides |
| 🧩 CFS | Custom Function System for discovering and loading user-defined functions |
| 🔌 JSS | JSONSystemShutdown switches for enabling or disabling Pyux infrastructure and scripts |
| 📚 Help | JSON-backed API catalogue, keyword search and interactive help menu |
| 🔊 Audio & speech | Sound playback, volume control, stop controls and text-to-speech |
| 🛠️ User tools | Interactive user panel, Python file editor and wheel-building workflow |

## 📦 Installation

### Requirements

- Python **3.10 or newer**
- The Pyux `1.2.1` wheel: `pyux-1.2.1-py3-none-any.whl`
- Internet access during installation may be needed to fetch dependencies that are not already installed.

### Install from the wheel

Download the Pyux wheel supplied with the project and open a terminal in the directory containing the file:

```bash
python -m pip install ./pyux-1.2.1-py3-none-any.whl
```

The wheel declares these dependencies, which `pip` installs automatically when available:

| Dependency | Version required | Main use in Pyux |
|---|---:|---|
| `pyfiglet` | `>=1.0.4, <2` | ASCII/FIGlet banners |
| `textual` | `>=0.70, <2` | Python source editor |
| `pygame` | `>=2.5, <3` | Audio playback |
| `blessed` | `>=1.20, <2` | Terminal handling for TUI |
| `rich` | `>=13, <15` | Styled terminal UI |
| `questionary` | `>=2, <3` | Interactive prompts and menus |
| `gTTS` | `>=2.5, <3` | Text-to-speech generation |

### ⚠️ Important package-name note

Do **not** use `pip install pyux` as the installation command for this `1.2.1` build. The `pyux` name on PyPI currently points to a different, older project. Install the supplied wheel directly. Before publishing this project to PyPI, its distribution name and availability should be resolved so users do not install the wrong package.

### Verify the installation

```bash
python -c "import pyux; print(pyux.__version__)"
```

Expected output for this wheel:

```text
1.2.1
```

## ⚡ Quick start

```python
import pyux

pyux.banner("I LOVE PYUX!")
print(pyux.rainbow("Welcome to Pyux!", force=True))
pyux.separator("=", 48)
pyux.center("Python Utility Experience")
```

`banner()`, `separator()` and the text-layout functions print their formatted output and also return it. `rainbow()` and `colorize()` return a string, so use `print()` when you want to display their result.

## 🖥️ Terminal utilities

### Fast and slow output

```python
import pyux

pyux.fastprint("Pyux is ready!", "Let's build something.", sep="\n")
pyux.slowprint("Typing effect...", delay=0.04)
```

- `fastprint(*values, sep=" ", end="\n", file=None)` behaves similarly to Python's built-in `print()`.
- `slowprint(text, delay=0.03, end="\n", file=None)` writes one character at a time. `delay` is the time in seconds between characters.
- `cls()` clears the terminal using the platform's available mechanism, with a fallback when terminal clearing is unavailable.

### Text banners and boxes

```python
import pyux

pyux.banner("PYUX", font="slant", char="=")
pyux.box("Welcome to Pyux\nMake Python more practical.", padding=1, border="+")
pyux.separator("-", 50)

reversed_text = pyux.reverse("Pyux")
print(reversed_text)
```

`banner()` uses FIGlet fonts. The bundled default is `standard`; other installed fonts such as `slant` and `small` can also be selected. Banner text is converted to ASCII, so some non-ASCII characters may be transliterated or replaced.

## 🌈 Colors and ANSI tools

```python
import pyux

print(pyux.colorize("Success", "green", force=True))
print(pyux.colorize("Warning", "yellow", force=True))
print(pyux.rainbow("Hello, colorful terminal!", force=True))

print("ANSI colors available:", pyux.supports_color())
pyux.ansicolor(mode="foreground", columns=8)
```

- `colorize(text, color="green", force=False)` returns the text wrapped in an ANSI foreground color.
- `rainbow(text, force=False)` colors non-whitespace characters with a repeating ANSI palette.
- `supports_color(file=None)` checks whether the target output stream appears to support ANSI colors.
- `ansicolor(mode="foreground", columns=16, file=None)` prints and returns a 256-color ANSI palette table.

The basic color names include `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan` and `white`; bright variants such as `bright_red` and `bright_cyan` are also defined. Use `force=True` to emit ANSI codes even when output is not detected as a TTY.

> ⚠️ **Color nesting note for 1.2.1:** `colorize()` and `rainbow()` currently emit ANSI reset codes. Wrapping an already-colored result inside another color function may reset the outer color unexpectedly. Nested color composition is therefore not guaranteed in this version.

## 📐 Text layout and animation

```python
import pyux

pyux.center("Centered title")
pyux.left("Left aligned")
pyux.right("Right aligned")
pyux.wrap("A long paragraph can be wrapped to fit the terminal width.", width=40)
pyux.marquee("Pyux — Python Utility Experience", repeat=2)
```

- `center(text, width=None)` centers every line.
- `left(text, width=None)` left-aligns every line.
- `right(text, width=None)` right-aligns every line.
- `wrap(text, width=None, break_long_words=True)` wraps paragraphs to a chosen width.
- `marquee(text, width=None, delay=0.08, repeat=1)` scrolls text across a terminal line. `repeat` is finite.

When `width` is omitted, layout helpers use the detected terminal width with a fallback value.

## ⏳ Loading bars, date and time

```python
import pyux

pyux.loadingbar1(duration=2, length=24, color="green")
pyux.loadingbar2("Downloading", duration=3, color="cyan")
pyux.loadingbar3("Finishing", duration=2, success_text="Done!")

pyux.date()
pyux.time()
pyux.livetime(duration=5)
```

- `loadingbar1()` displays a progress bar and percentage.
- `loadingbar2(text=...)` adds a label to the progress bar.
- `loadingbar3(text=..., success_text=...)` also prints a completion message.
- `date()` prints and returns the local date (`YYYY-MM-DD`).
- `time()` prints and returns the local time (`HH:MM:SS`).
- `livetime(duration=5.0)` displays a live-updating clock for a limited duration. Press `Ctrl+C` to stop it early.

## 🧠 System and environment information

```python
import pyux

pyux.platform_info()
pyux.python_info()
pyux.memory_info()
pyux.cpu_info()
pyux.disk_info(".")
pyux.environment(show_values=False)
```

The information helpers return dictionaries and display a readable summary. They provide best-effort system information; a field that cannot be read may be reported as unavailable.

`environment(show_values=True)` inspects environment variables. Names that look like they contain secrets are masked by the implementation. This is a safety convenience, **not a guarantee that every secret can be detected**. Use `show_values=False` when you do not want environment values displayed at all.

## ⚙️ JSON configuration

Pyux loads defaults from its bundled `configuration/default.json` and stores user settings in a separate JSON file. By default, the user configuration directory is `~/.pyux/`.

```python
import pyux

# Read the effective configuration
settings = pyux.get_config()
print(settings["audio"]["volume"])

# Change and persist a setting using a dotted key
pyux.set_config("audio.volume", 0.6)
pyux.set_config("tts.language", "en")

# Find the config file and restore defaults when needed
print(pyux.config_path())
# pyux.reset_config()
```

The default configuration contains these sections:

| Section | Example settings |
|---|---|
| `audio` | `enabled`, `volume`, mixer frequency, channels and buffer |
| `tts` | `enabled`, `language`, `slow`, `timeout`, `playback`, `keep_file`, `output_path` |
| `ui` | `enabled`, `theme`, `color` |
| `features` | `help`, `runner`, `cfs`, `tui` |
| `paths` | `user_functions` |

`set_config()` validates supported values and writes the updated JSON configuration. `reset_config()` writes the bundled defaults again.

### Custom configuration location

Set `PYUX_HOME` before starting Python to move Pyux's user data directory:

```bash
# Linux / macOS
export PYUX_HOME="$HOME/my-pyux-data"

# Windows PowerShell
$env:PYUX_HOME = "$HOME\my-pyux-data"
```

Pyux uses this directory for files such as `config.json` and `shutdown.json`, and for the optional external CFS functions directory.

The configuration loader also supports these environment overrides:

- `PYUX_TTS_LANGUAGE` — overrides the text-to-speech language.
- `PYUX_AUDIO_VOLUME` — overrides the audio volume; the value must be numeric and within `0.0` to `1.0`.

## 🧩 Custom Function System (CFS)

The **Custom Function System (CFS)** discovers functions written in separate `.py` files and makes their callable functions available through the `pyux` namespace.

### Example function

Create a file named `greetings.py` inside the package's `pyux/user_functions/` directory:

```python
# pyux/user_functions/greetings.py

def greet(name="developer"):
    return f"Hello, {name}! Welcome to Pyux."
```

Then use the function:

```python
import pyux

print(pyux.greet("Ada"))
print(pyux.list_user_functions())
```

After changing a function file that has already been loaded, clear the CFS cache with:

```python
pyux.refresh_cfs()
```

CFS also checks the optional external directory `functions/` inside `PYUX_HOME` (or `~/.pyux/functions/` when `PYUX_HOME` is not set). Function discovery reads Python syntax without importing every file. A custom module is imported when one of its functions is first resolved.

> 🔐 **Security:** CFS loads Python code into the current process. Top-level statements in a custom function file execute when that module is loaded. Only add files you wrote or trust, and review custom code before using it.

### User panels

```python
import pyux

# Rich + Questionary interactive panel
pyux.user_panel()

# Simple terminal-based CFS panel
pyux.userp()
```

The interactive panel includes options for creating a wheel, creating a function file, listing discovered functions, editing Python files and viewing JSS status. The simple panel provides the core CFS workflow in a text menu.

## 🔌 JSONSystemShutdown (JSS)

**JSS** stores runtime enable/disable switches in `shutdown.json`. It can control Pyux infrastructure entries such as audio, CFS, runner, help and TUI, as well as individual Python files used with the Pyux runner.

```python
import pyux

# Inspect JSS settings
print(pyux.jss_status())

# Disable or enable a named infrastructure feature
pyux.jss_set_enabled("audio", False)
pyux.jss_set_enabled("audio", True)

# Disable a particular script path for pyux.run()
pyux.jss_set_file_enabled("./scripts/example.py", False)
```

The JSON structure is conceptually similar to:

```json
{
  "version": 1,
  "infrastructure": {
    "audio": true,
    "cfs": true,
    "runner": true,
    "help": true,
    "tui": true
  },
  "code_files": {}
}
```

JSS is a feature-control mechanism. It is **not** an operating-system shutdown tool and it is not a security sandbox.

## 🔊 Audio and text-to-speech

### Play a sound

```python
import pyux

pyux.volume(0.7)                     # Volume range: 0.0–1.0
channel = pyux.play_sound("assets/click.wav")
# pyux.play_sound("assets/intro.wav", seconds=3)
pyux.stop_music()
```

- `play_sound(path, seconds=None)` plays an audio file. When `seconds` is supplied, playback is limited to that duration.
- `volume(value)` sets the Pyux-managed volume between `0.0` and `1.0`.
- `stop_music()` stops active Pyux-managed sound or streamed music playback.

Supported audio formats depend on the installed Pygame/SDL_mixer build and the platform's audio environment.

### Speak text

```python
import pyux

pyux.speak("Hello from Pyux!", lang="en")
pyux.speak("Merhaba dünya!", lang="tr", slow=False)

# Save generated speech to an MP3 file
pyux.speak("This audio will be saved.", lang="en", save_to="speech.mp3")
```

`speak()` uses **gTTS** to generate speech and **Pygame** for playback by default. Generating speech through gTTS requires an internet connection. Playback can be controlled through the `tts` and `audio` configuration sections. With `wait=True` (the default), the function waits for playback to finish.

## 📚 Built-in help system

Pyux includes a JSON-based function catalogue at `configuration/pyux_help.json`.

```python
import pyux

# List available help topics
pyux.help()

# Get details for one API
pyux.help("rainbow")

# Search function names and descriptions
pyux.help(search="color")

# Open the interactive help menu
pyux.help_menu()
```

The interactive help menu uses Rich, Blessed and Questionary to list functions, search the catalogue and show function details. The JSON catalogue can also include custom-function documentation.

## ▶️ Run a Python script

```python
import pyux

namespace = pyux.run("scripts/example.py")
```

`run(path)` runs a `.py` file as `__main__`, temporarily adds its directory to `sys.path` so sibling imports can work, and returns the script's global namespace.

> ⚠️ `pyux.run()` executes code in the current Python process. It is **not a sandbox**. Never use it to execute untrusted scripts.

## 🧭 Public API reference

The following table summarizes the main functions exposed by the `pyux` package in the `1.2.1` wheel.

| Function | Purpose |
|---|---|
| `run(path)` | Execute a Python script as `__main__` |
| `banner(text, ...)` | Render and print an ASCII/FIGlet banner |
| `box(text, ...)` | Print a bordered text box |
| `separator(char, length)` | Print a horizontal separator |
| `reverse(text)` | Return reversed text |
| `colorize(text, color, ...)` | Return ANSI-colored text |
| `rainbow(text, ...)` | Return rainbow-colored text |
| `supports_color(file=None)` | Detect apparent ANSI color support |
| `ansicolor(mode, columns, ...)` | Print a 256-color palette |
| `fastprint(*values, ...)` | Print values immediately |
| `slowprint(text, delay, ...)` | Print text character by character |
| `cls()` | Clear the terminal |
| `center(text, width)` | Center-align text |
| `left(text, width)` | Left-align text |
| `right(text, width)` | Right-align text |
| `wrap(text, width, ...)` | Wrap text to a width |
| `marquee(text, ...)` | Scroll text across the terminal |
| `loadingbar1(...)` | Basic progress bar |
| `loadingbar2(text, ...)` | Labeled progress bar |
| `loadingbar3(text, ...)` | Progress bar with completion message |
| `date()` / `time()` / `livetime()` | Date, time and live clock |
| `platform_info()` | Operating-system details |
| `python_info()` | Python runtime details |
| `memory_info()` | Memory details |
| `cpu_info()` | Processor details |
| `disk_info(path)` | Disk capacity and free space |
| `environment(show_values=True)` | Inspect environment variables |
| `get_config()` | Read effective configuration |
| `set_config(key, value)` | Change and save a configuration value |
| `reset_config()` | Restore default configuration |
| `config_path()` | Return the user configuration path |
| `list_user_functions()` | List discovered CFS functions |
| `refresh_cfs()` | Clear the CFS function cache |
| `userp()` / `user_panel()` | Open user management panels |
| `help(topic)` / `help(search=...)` | Search and display API documentation |
| `help_menu()` | Open the interactive help menu |
| `play_sound(path, seconds=None)` | Play a sound file |
| `volume(value)` / `stop_music()` | Manage sound playback |
| `speak(text, ...)` | Generate and play or save speech |
| `jss_status()` | Read JSS settings |
| `jss_set_enabled(name, enabled)` | Toggle a JSS infrastructure feature |
| `jss_set_file_enabled(path, enabled)` | Toggle a script path in JSS |
| `christmas(path=None)` | Run the bundled Christmas demo script |

For exact parameter definitions and current help-catalogue details, use `pyux.help("function_name")`.

## 🗂️ Package structure

The `1.2.1` wheel contains this high-level structure:

```text
pyux/
├── __init__.py
├── configuration/
│   ├── default.json
│   └── pyux_help.json
├── functions/
│   ├── ansi_tools.py
│   ├── audio.py
│   ├── christmas/
│   │   └── main.py
│   ├── christmas_tools.py
│   ├── colors.py
│   ├── datetime_tools.py
│   ├── help_tools.py
│   ├── loading.py
│   ├── speech.py
│   ├── terminal.py
│   ├── text_layout.py
│   └── text_tools.py
├── system/
│   ├── cfs.py
│   ├── config.py
│   ├── editor.py
│   ├── jss.py
│   ├── otodef.py
│   ├── runner.py
│   ├── system_info.py
│   ├── tui.py
│   └── userp.py
└── user_functions/
    └── rainbow.py
```

## 🧪 Known limitations and practical notes

- 🐍 **Python version:** the `1.2.1` wheel declares Python `>=3.10`.
- 🌈 **Nested ANSI colors:** nested `colorize()` / `rainbow()` output is not guaranteed in this version.
- 🔊 **Audio:** playback depends on Pygame, SDL_mixer and an available audio environment.
- 🗣️ **Text-to-speech:** gTTS requires an internet connection to generate speech.
- 🔐 **Custom functions:** CFS imports and executes trusted Python modules in the current process.
- ▶️ **Script runner:** `run()` is not a sandbox; only execute scripts you trust.
- 🧾 **Environment inspection:** secret-like variable names are masked, but this is not a complete secret-detection system.

## 🤝 Contributing

Contributions, bug reports, documentation improvements and feature suggestions are welcome.

1. ⭐ Star the repository if you find Pyux useful.
2. 🐛 Open an issue with a clear description and steps to reproduce a bug.
3. 💡 Suggest improvements or new utilities.
4. 🔧 Submit a pull request with a focused change and relevant tests or examples.
5. 📚 Help improve the README, Wiki and API examples.

🔗 **GitHub repository:** <https://github.com/GalaxyRed0/FuncPy>

📸 **Instagram:** <https://www.instagram.com/pyux_official/>

## 📜 License

Pyux is distributed under the **MIT License**. See the [`LICENSE`](LICENSE) file for the complete license text.

---

<a id="türkçe"></a>
# 🇹🇷 Türkçe

## ✨ Pyux nedir?

**Pyux (Python Utility Experience)**, Python geliştiricilerinin günlük işlerini kolaylaştırmayı hedefleyen bir yardımcı araç paketidir. Terminal araçlarını, metin biçimlendirmeyi, ANSI renklerini, sistem bilgilerini, JSON yapılandırmasını, kullanıcı fonksiyonlarını, yardım sistemini ve ses özelliklerini tek bir `import` altında bir araya getirir:

```python
import pyux
```

Pyux'in amacı, her projede tekrar tekrar yazılan yardımcı kodları azaltmak ve komut satırı uygulamalarını daha kolay özelleştirilebilir hale getirmektir. Pyux, Python'ın veya özel amaçlı framework'lerin yerine geçmez; farklı ihtiyaçlar için kullanılabilecek yardımcı fonksiyonlar sunar.

> 📌 **Bu README'nin kapsamı:** Bu belge, sağlanan `1.2.1` wheel dosyasındaki kodu açıklar. Bu wheel'in gereksinimi **Python 3.10 veya üzeridir**.

## 🚀 Özellikler

| Alan | Özellikler |
|---|---|
| 🖥️ Terminal araçları | Ekran temizleme, hızlı yazdırma ve harf harf yazdırma |
| 🌈 ANSI renkleri | Tek renkli metin, rainbow çıktısı, renk desteği kontrolü ve 256 renk paleti |
| 🧱 Metin grafikleri | FIGlet banner, ayraç, ASCII kutu ve metni ters çevirme |
| 📐 Metin düzeni | Ortaya/sola/sağa hizalama, satır kaydırma ve kayan yazı |
| ⏳ İlerleme ve zaman | Üç ilerleme çubuğu stili, tarih, saat ve canlı saat |
| 🧠 Sistem bilgileri | Platform, Python, bellek, CPU, disk ve ortam değişkenleri |
| ⚙️ Yapılandırma | Doğrulamalı, kalıcı JSON yapılandırması ve ortam değişkeni geçersiz kılmaları |
| 🧩 CFS | Kullanıcı fonksiyonlarını keşfetme ve yükleme sistemi |
| 🔌 JSS | Pyux altyapısını ve Python dosyalarını etkinleştirip devre dışı bırakma sistemi |
| 📚 Yardım sistemi | JSON tabanlı API kataloğu, arama ve etkileşimli yardım menüsü |
| 🔊 Ses ve konuşma | Ses çalma, ses düzeyi ayarı, durdurma ve metin seslendirme |
| 🛠️ Kullanıcı araçları | Kullanıcı paneli, Python dosya düzenleyicisi ve wheel oluşturma süreci |

## 📦 Kurulum

### Gereksinimler

- Python **3.10 veya üzeri**
- Projeyle birlikte sağlanan `pyux-1.2.1-py3-none-any.whl` dosyası
- Önceden yüklenmemiş bağımlılıkları indirmek için kurulum sırasında internet bağlantısı gerekebilir.

### Wheel dosyasından kurulum

Pyux wheel dosyasını indirdikten sonra terminali dosyanın bulunduğu klasörde aç:

```bash
python -m pip install ./pyux-1.2.1-py3-none-any.whl
```

Wheel dosyası şu bağımlılıkları bildirir; eksik olanlar `pip` tarafından otomatik yüklenir:

| Bağımlılık | Gerekli sürüm | Pyux içindeki temel kullanım |
|---|---:|---|
| `pyfiglet` | `>=1.0.4, <2` | ASCII/FIGlet banner |
| `textual` | `>=0.70, <2` | Python kaynak kodu düzenleyicisi |
| `pygame` | `>=2.5, <3` | Ses oynatma |
| `blessed` | `>=1.20, <2` | TUI için terminal yönetimi |
| `rich` | `>=13, <15` | Biçimlendirilmiş terminal arayüzü |
| `questionary` | `>=2, <3` | Etkileşimli menüler ve sorular |
| `gTTS` | `>=2.5, <3` | Metinden sese dönüştürme |

### ⚠️ Paket adı hakkında önemli not

Bu `1.2.1` sürümünü kurmak için **`pip install pyux` komutunu kullanma**. PyPI'daki `pyux` adı şu anda farklı ve daha eski bir projeye ait. Doğru sürümü yüklemek için yukarıdaki gibi doğrudan sağlanan wheel dosyasını kullan. Bu projeyi PyPI'da yayımlamadan önce dağıtım paketinin adı ve kullanılabilirliği netleştirilmelidir.

### Kurulumu doğrula

```bash
python -c "import pyux; print(pyux.__version__)"
```

Beklenen çıktı:

```text
1.2.1
```

## ⚡ Hızlı başlangıç

```python
import pyux

pyux.banner("I LOVE PYUX!")
print(pyux.rainbow("Pyux'e hoş geldin!", force=True))
pyux.separator("=", 48)
pyux.center("Python Utility Experience")
```

`banner()`, `separator()` ve metin hizalama fonksiyonları biçimlendirilmiş çıktıyı terminale yazar ve aynı zamanda geri döndürür. `rainbow()` ve `colorize()` ise metin döndürür; ekranda göstermek için `print()` kullanılır.

## 🖥️ Terminal araçları

### Hızlı ve yavaş yazdırma

```python
import pyux

pyux.fastprint("Pyux hazır!", "Hadi bir şeyler geliştirelim.", sep="\n")
pyux.slowprint("Yazma efekti...", delay=0.04)
```

- `fastprint(*values, sep=" ", end="\n", file=None)`: Python'ın yerleşik `print()` fonksiyonuna benzer şekilde hızlı çıktı verir.
- `slowprint(text, delay=0.03, end="\n", file=None)`: Metni karakter karakter yazar. `delay`, karakterler arasındaki saniye cinsinden bekleme süresidir.
- `cls()`: İşletim sisteminin kullanılabilir yöntemini kullanarak terminali temizler; temizleme desteklenmediğinde alternatif çıktı kullanır.

### Banner ve metin kutuları

```python
import pyux

pyux.banner("PYUX", font="slant", char="=")
pyux.box("Pyux'e hoş geldin\nPython'ı daha pratik kullan.", padding=1, border="+")
pyux.separator("-", 50)

ters_metin = pyux.reverse("Pyux")
print(ters_metin)
```

`banner()` FIGlet yazı tiplerini kullanır. Varsayılan yazı tipi `standard`'dır; sistemde yüklü `slant` ve `small` gibi yazı tipleri de seçilebilir. Banner metni ASCII'ye dönüştürüldüğü için ASCII dışındaki bazı karakterler dönüştürülebilir veya değiştirilebilir.

## 🌈 Renkler ve ANSI araçları

```python
import pyux

print(pyux.colorize("Başarılı", "green", force=True))
print(pyux.colorize("Uyarı", "yellow", force=True))
print(pyux.rainbow("Renkli terminal!", force=True))

print("ANSI renk desteği:", pyux.supports_color())
pyux.ansicolor(mode="foreground", columns=8)
```

- `colorize(text, color="green", force=False)`: ANSI ön plan rengiyle biçimlendirilmiş metin döndürür.
- `rainbow(text, force=False)`: Boşluk dışındaki karakterleri tekrarlanan bir ANSI renk paletiyle renklendirir.
- `supports_color(file=None)`: Hedef çıktı akışının ANSI renklerini destekliyor gibi görünüp görünmediğini kontrol eder.
- `ansicolor(mode="foreground", columns=16, file=None)`: 256 renkli ANSI paletini yazdırır ve metin olarak döndürür.

Temel renk adları arasında `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan` ve `white` bulunur. `bright_red` ve `bright_cyan` gibi parlak renk seçenekleri de tanımlıdır. Terminal renk desteği algılanmasa bile ANSI kodlarını üretmek için `force=True` kullanılabilir.

> ⚠️ **1.2.1 sürümünde iç içe renk kullanımı:** `colorize()` ve `rainbow()` ANSI sıfırlama kodları üretir. Önceden renklendirilmiş bir metni yeniden başka bir renk fonksiyonuna vermek dış rengin beklenmedik şekilde sıfırlanmasına neden olabilir. Bu sürümde iç içe renk biçimlendirmesi garanti edilmez.

## 📐 Metin hizalama ve animasyon

```python
import pyux

pyux.center("Ortalanmış başlık")
pyux.left("Sola hizalı")
pyux.right("Sağa hizalı")
pyux.wrap("Uzun metinler terminal genişliğine göre satırlara bölünebilir.", width=40)
pyux.marquee("Pyux — Python Utility Experience", repeat=2)
```

- `center(text, width=None)`: Her satırı ortalar.
- `left(text, width=None)`: Her satırı sola hizalar.
- `right(text, width=None)`: Her satırı sağa hizalar.
- `wrap(text, width=None, break_long_words=True)`: Paragrafları belirtilen genişliğe göre satırlara böler.
- `marquee(text, width=None, delay=0.08, repeat=1)`: Metni terminal satırında kaydırır. `repeat` sonlu bir tekrar sayısıdır.

`width` verilmezse metin düzeni fonksiyonları algılanan terminal genişliğini kullanır; bu bilgi alınamazsa yedek bir genişliğe başvurulur.

## ⏳ Yükleme çubukları, tarih ve saat

```python
import pyux

pyux.loadingbar1(duration=2, length=24, color="green")
pyux.loadingbar2("İndiriliyor", duration=3, color="cyan")
pyux.loadingbar3("Tamamlanıyor", duration=2, success_text="Bitti!")

pyux.date()
pyux.time()
pyux.livetime(duration=5)
```

- `loadingbar1()`: Yüzde bilgili temel ilerleme çubuğu gösterir.
- `loadingbar2(text=...)`: İlerleme çubuğuna etiket ekler.
- `loadingbar3(text=..., success_text=...)`: Tamamlanma mesajı da yazdırır.
- `date()`: Yerel tarihi (`YYYY-MM-DD`) yazdırır ve döndürür.
- `time()`: Yerel saati (`HH:MM:SS`) yazdırır ve döndürür.
- `livetime(duration=5.0)`: Belirli bir süre canlı saat gösterir. Erken durdurmak için `Ctrl+C` kullanılabilir.

## 🧠 Sistem ve ortam bilgileri

```python
import pyux

pyux.platform_info()
pyux.python_info()
pyux.memory_info()
pyux.cpu_info()
pyux.disk_info(".")
pyux.environment(show_values=False)
```

Bilgi fonksiyonları sözlük (`dict`) döndürür ve okunabilir bir özet gösterir. Bunlar mümkün olan sistem bilgilerini toplamaya çalışır; okunamayan alanlar kullanılamıyor olarak raporlanabilir.

`environment(show_values=True)` ortam değişkenlerini inceler. Gizli bilgi içeriyor gibi görünen değişken adlarının değerleri maskelenir. Bu özellik kullanışlı bir korumadır ancak **her gizli değerin tespit edileceği garantisini vermez**. Ortam değişkenlerinin değerlerinin hiç gösterilmesini istemiyorsan `show_values=False` kullan.

## ⚙️ JSON yapılandırma sistemi

Pyux varsayılan ayarları pakete dahil edilen `configuration/default.json` dosyasından alır ve kullanıcı ayarlarını ayrı bir JSON dosyasında saklar. Varsayılan kullanıcı yapılandırma klasörü `~/.pyux/` dizinidir.

```python
import pyux

# Etkin yapılandırmayı oku
ayarlar = pyux.get_config()
print(ayarlar["audio"]["volume"])

# Noktalı anahtar ile ayarı değiştir ve kaydet
pyux.set_config("audio.volume", 0.6)
pyux.set_config("tts.language", "tr")

# Yapılandırma dosyasının yolunu gör
print(pyux.config_path())
# Varsayılan ayarlara dönmek için:
# pyux.reset_config()
```

Varsayılan yapılandırma şu bölümleri içerir:

| Bölüm | Örnek ayarlar |
|---|---|
| `audio` | `enabled`, `volume`, mixer frekansı, kanal sayısı ve buffer |
| `tts` | `enabled`, `language`, `slow`, `timeout`, `playback`, `keep_file`, `output_path` |
| `ui` | `enabled`, `theme`, `color` |
| `features` | `help`, `runner`, `cfs`, `tui` |
| `paths` | `user_functions` |

`set_config()` desteklenen değerleri doğrular ve güncellenmiş JSON dosyasını kaydeder. `reset_config()` paket içindeki varsayılan ayarları yeniden yazar.

### Yapılandırma klasörünü değiştirme

Python'ı başlatmadan önce `PYUX_HOME` ortam değişkenini ayarlayarak Pyux kullanıcı verilerinin tutulduğu klasörü değiştirebilirsin:

```bash
# Linux / macOS
export PYUX_HOME="$HOME/my-pyux-data"

# Windows PowerShell
$env:PYUX_HOME = "$HOME\my-pyux-data"
```

Pyux bu klasörü `config.json`, `shutdown.json` ve isteğe bağlı harici CFS fonksiyonları gibi dosyalar için kullanır.

Yapılandırma yükleyicisi şu ortam değişkeni geçersiz kılmalarını da destekler:

- `PYUX_TTS_LANGUAGE`: Metin seslendirme dilini değiştirir.
- `PYUX_AUDIO_VOLUME`: Ses seviyesini değiştirir. Sayısal olmalı ve `0.0`–`1.0` aralığında kalmalıdır.

## 🧩 Custom Function System (CFS)

**Custom Function System (CFS)**, ayrı `.py` dosyalarında yazılan fonksiyonları keşfeder ve çağrılabilir fonksiyonları `pyux` ad alanı üzerinden kullanılabilir hale getirir.

### Örnek kullanıcı fonksiyonu

Paket içindeki `pyux/user_functions/` klasörüne `greetings.py` adında bir dosya oluştur:

```python
# pyux/user_functions/greetings.py

def greet(name="developer"):
    return f"Merhaba, {name}! Pyux'e hoş geldin."
```

Ardından fonksiyonu kullan:

```python
import pyux

print(pyux.greet("Ada"))
print(pyux.list_user_functions())
```

Daha önce yüklenmiş bir fonksiyon dosyasını değiştirdiğinde CFS önbelleğini temizlemek için:

```python
pyux.refresh_cfs()
```

CFS ayrıca `PYUX_HOME` klasörünün içindeki isteğe bağlı `functions/` dizinini de kontrol eder. `PYUX_HOME` ayarlı değilse bu klasör `~/.pyux/functions/` olur. Fonksiyon keşfi, dosyaları tek tek import etmek yerine Python AST yapısını tarar. Kullanıcı modülü, içindeki bir fonksiyon ilk kez çözümlendiğinde içe aktarılır.

> 🔐 **Güvenlik:** CFS Python kodunu mevcut sürece yükler. Kullanıcı fonksiyon dosyasındaki en üst düzey ifadeler, modül yüklendiğinde çalışır. Yalnızca kendi yazdığın veya güvendiğin dosyaları ekle; kullanmadan önce kodları incele.

### Kullanıcı panelleri

```python
import pyux

# Rich + Questionary tabanlı etkileşimli panel
pyux.user_panel()

# Basit terminal menüsü
pyux.userp()
```

Etkileşimli panel; wheel oluşturma, fonksiyon dosyası oluşturma, fonksiyonları listeleme, Python dosyalarını düzenleme ve JSS durumunu görüntüleme seçenekleri içerir. Basit panel ise temel CFS iş akışını metin tabanlı menüyle sunar.

## 🔌 JSONSystemShutdown (JSS)

**JSS**, çalışma zamanı etkinleştirme/devre dışı bırakma ayarlarını `shutdown.json` dosyasında saklar. Ses, CFS, runner, help ve TUI gibi Pyux altyapı bileşenlerini ve Pyux Runner ile çalıştırılan belirli Python dosyalarını kontrol edebilir.

```python
import pyux

# JSS ayarlarını görüntüle
print(pyux.jss_status())

# Bir altyapı özelliğini devre dışı bırak veya etkinleştir
pyux.jss_set_enabled("audio", False)
pyux.jss_set_enabled("audio", True)

# pyux.run() için belirli bir dosya yolunu devre dışı bırak
pyux.jss_set_file_enabled("./scripts/example.py", False)
```

JSON dosyasının yapısı genel olarak şöyledir:

```json
{
  "version": 1,
  "infrastructure": {
    "audio": true,
    "cfs": true,
    "runner": true,
    "help": true,
    "tui": true
  },
  "code_files": {}
}
```

JSS bir özellik kontrol mekanizmasıdır. **İşletim sistemini kapatmaz ve güvenlik sandbox'ı değildir.**

## 🔊 Ses ve metin seslendirme

### Ses dosyası oynatma

```python
import pyux

pyux.volume(0.7)                     # Ses aralığı: 0.0–1.0
kanal = pyux.play_sound("assets/click.wav")
# pyux.play_sound("assets/intro.wav", seconds=3)
pyux.stop_music()
```

- `play_sound(path, seconds=None)`: Ses dosyasını oynatır. `seconds` verilirse oynatma bu süreyle sınırlandırılır.
- `volume(value)`: Pyux tarafından yönetilen ses seviyesini `0.0` ile `1.0` arasında ayarlar.
- `stop_music()`: Etkin Pyux ses kanalını veya akışlı müzik oynatımını durdurur.

Desteklenen ses biçimleri kullanılan Pygame/SDL_mixer yapısına ve platformun ses ortamına bağlıdır.

### Metni seslendirme

```python
import pyux

pyux.speak("Merhaba dünya!", lang="tr")
pyux.speak("Hello world!", lang="en", slow=False)

# Üretilen sesi MP3 dosyasına kaydet
pyux.speak("Bu ses dosyaya kaydedilecek.", lang="tr", save_to="konusma.mp3")
```

`speak()` metni sese dönüştürmek için **gTTS**, varsayılan oynatma için **Pygame** kullanır. gTTS ile ses oluşturmak internet bağlantısı gerektirir. Oynatma davranışı `tts` ve `audio` yapılandırma bölümlerinden kontrol edilebilir. Varsayılan `wait=True` değeri, ses bitene kadar fonksiyonun beklemesini sağlar.

## 📚 Yerleşik yardım sistemi

Pyux, fonksiyon kataloğunu `configuration/pyux_help.json` dosyasında JSON biçiminde tutar.

```python
import pyux

# Yardım konularını listele
pyux.help()

# Bir API'nin ayrıntılarını gör
pyux.help("rainbow")

# Fonksiyon adı ve açıklamalar içinde ara
pyux.help(search="color")

# Etkileşimli yardım menüsünü aç
pyux.help_menu()
```

Etkileşimli yardım menüsü fonksiyonları listeler, katalogda arama yapar ve seçilen fonksiyonun ayrıntılarını gösterir. Menü Rich, Blessed ve Questionary kullanır. JSON kataloğuna özel kullanıcı fonksiyonlarının dokümantasyonu da eklenebilir.

## ▶️ Python dosyası çalıştırma

```python
import pyux

namespace = pyux.run("scripts/example.py")
```

`run(path)`, `.py` dosyasını `__main__` olarak çalıştırır. Kardeş modüllerin import edilebilmesi için dosyanın klasörünü geçici olarak `sys.path` içine ekler ve betiğin global ad alanını sözlük olarak döndürür.

> ⚠️ `pyux.run()` kodu mevcut Python sürecinde çalıştırır. **Bir sandbox değildir.** Güvenmediğin Python dosyalarını çalıştırma.

## 🧭 Genel API başvuru tablosu

Aşağıdaki tablo, `1.2.1` wheel'indeki `pyux` paketinin temel fonksiyonlarını özetler.

| Fonksiyon | Görevi |
|---|---|
| `run(path)` | Python dosyasını `__main__` olarak çalıştırır |
| `banner(text, ...)` | ASCII/FIGlet banner üretip yazdırır |
| `box(text, ...)` | Kenarlıklı metin kutusu yazdırır |
| `separator(char, length)` | Yatay ayraç yazdırır |
| `reverse(text)` | Metni ters sırada döndürür |
| `colorize(text, color, ...)` | ANSI renkli metin döndürür |
| `rainbow(text, ...)` | Rainbow renkli metin döndürür |
| `supports_color(file=None)` | ANSI renk desteğini algılamaya çalışır |
| `ansicolor(mode, columns, ...)` | 256 renk paletini yazdırır |
| `fastprint(*values, ...)` | Hızlı çıktı verir |
| `slowprint(text, delay, ...)` | Metni karakter karakter yazdırır |
| `cls()` | Terminali temizler |
| `center(text, width)` | Metni ortalar |
| `left(text, width)` | Metni sola hizalar |
| `right(text, width)` | Metni sağa hizalar |
| `wrap(text, width, ...)` | Metni belirtilen genişliğe göre böler |
| `marquee(text, ...)` | Metni terminalde kaydırır |
| `loadingbar1(...)` | Temel ilerleme çubuğu |
| `loadingbar2(text, ...)` | Etiketli ilerleme çubuğu |
| `loadingbar3(text, ...)` | Tamamlanma mesajlı ilerleme çubuğu |
| `date()` / `time()` / `livetime()` | Tarih, saat ve canlı saat |
| `platform_info()` | İşletim sistemi bilgileri |
| `python_info()` | Python çalışma zamanı bilgileri |
| `memory_info()` | Bellek bilgileri |
| `cpu_info()` | İşlemci bilgileri |
| `disk_info(path)` | Disk kapasitesi ve boş alan |
| `environment(show_values=True)` | Ortam değişkenlerini inceler |
| `get_config()` | Etkin yapılandırmayı okur |
| `set_config(key, value)` | Yapılandırma ayarını değiştirip kaydeder |
| `reset_config()` | Varsayılan ayarları geri yükler |
| `config_path()` | Kullanıcı yapılandırma dosyasının yolunu verir |
| `list_user_functions()` | Bulunan CFS fonksiyonlarını listeler |
| `refresh_cfs()` | CFS fonksiyon önbelleğini temizler |
| `userp()` / `user_panel()` | Kullanıcı yönetim panellerini açar |
| `help(topic)` / `help(search=...)` | API dokümantasyonunu arar ve gösterir |
| `help_menu()` | Etkileşimli yardım menüsünü açar |
| `play_sound(path, seconds=None)` | Ses dosyası oynatır |
| `volume(value)` / `stop_music()` | Ses oynatımını yönetir |
| `speak(text, ...)` | Konuşma üretir ve oynatır veya kaydeder |
| `jss_status()` | JSS ayarlarını okur |
| `jss_set_enabled(name, enabled)` | JSS altyapı özelliğini açar/kapatır |
| `jss_set_file_enabled(path, enabled)` | JSS içinde dosya yolunu açar/kapatır |
| `christmas(path=None)` | Pakete dahil Noel demo betiğini çalıştırır |

Kesin parametre bilgileri ve yardım kataloğundaki ayrıntılar için `pyux.help("fonksiyon_adi")` kullan.

## 🗂️ Paket klasör yapısı

`1.2.1` wheel dosyasındaki üst düzey yapı:

```text
pyux/
├── __init__.py
├── configuration/
│   ├── default.json
│   └── pyux_help.json
├── functions/
│   ├── ansi_tools.py
│   ├── audio.py
│   ├── christmas/
│   │   └── main.py
│   ├── christmas_tools.py
│   ├── colors.py
│   ├── datetime_tools.py
│   ├── help_tools.py
│   ├── loading.py
│   ├── speech.py
│   ├── terminal.py
│   ├── text_layout.py
│   └── text_tools.py
├── system/
│   ├── cfs.py
│   ├── config.py
│   ├── editor.py
│   ├── jss.py
│   ├── otodef.py
│   ├── runner.py
│   ├── system_info.py
│   ├── tui.py
│   └── userp.py
└── user_functions/
    └── rainbow.py
```

## 🧪 Bilinen sınırlar ve kullanım notları

- 🐍 **Python sürümü:** `1.2.1` wheel'i Python `>=3.10` gerektirir.
- 🌈 **İç içe ANSI renkleri:** Bu sürümde iç içe `colorize()` / `rainbow()` kullanımı garanti edilmez.
- 🔊 **Ses:** Oynatma Pygame, SDL_mixer ve kullanılabilir bir ses ortamına bağlıdır.
- 🗣️ **Metin seslendirme:** gTTS ile ses oluşturmak internet bağlantısı gerektirir.
- 🔐 **Kullanıcı fonksiyonları:** CFS, güvenilen Python modüllerini mevcut süreçte import eder ve çalıştırır.
- ▶️ **Dosya çalıştırıcı:** `run()` bir sandbox değildir; yalnızca güvendiğin dosyaları çalıştır.
- 🧾 **Ortam değişkenleri:** Gizli bilgiye benzeyen adlar maskelenir ancak bu tam kapsamlı bir gizli bilgi algılama sistemi değildir.

## 🤝 Katkıda bulun

Pyux'in gelişimine katkılar, hata raporları, dokümantasyon düzenlemeleri ve yeni özellik önerileri memnuniyetle karşılanır.

1. ⭐ Pyux'i faydalı buluyorsan GitHub deposuna yıldız ver.
2. 🐛 Hata bulursan açıklama ve yeniden üretme adımlarıyla issue aç.
3. 💡 Yeni özellik veya iyileştirme önerilerini paylaş.
4. 🔧 Küçük ve odaklı değişiklikler içeren pull request gönder.
5. 📚 README, Wiki ve API örneklerinin geliştirilmesine yardım et.

🔗 **GitHub deposu:** <https://github.com/GalaxyRed0/FuncPy>

📸 **Instagram:** <https://www.instagram.com/pyux_official/>

## 📜 Lisans

Pyux **MIT Lisansı** ile dağıtılır. Lisansın tam metni için [`LICENSE`](LICENSE) dosyasına bak.

---

<p align="center">
  💜 <strong>Pyux — Code with creativity. Build with simplicity.</strong>
</p>
