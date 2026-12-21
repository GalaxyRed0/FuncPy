<h1 align="center">🌈 Pyux</h1>

<p align="center">
  <strong>Tek <code>import</code> ile renkli, animasyonlu ve yapılandırılabilir Python terminal araçları.</strong><br>
  One import for colorful, animated, configurable Python terminal tools.
</p>

<p align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-1.2.1-8b5cf6">
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-3776AB">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-22c55e">
</p>

<p align="center">
  <a href="#english">🇬🇧 English</a> · <a href="#türkçe">🇹🇷 Türkçe</a>
</p>

<!-- TODO: Buraya 10-15 saniyelik terminal GIF'i ekle (asciinema / VHS):
     banner + rainbow + loadingbar + marquee
<p align="center"><img src="docs/demo.gif" alt="Pyux demo" width="720"></p>
-->

---

<a id="english"></a>
# 🇬🇧 English

## What is Pyux?

Pyux (Python Utility Experience) bundles the helpers you keep rewriting for command-line apps: ANSI colors, FIGlet banners, progress bars, text layout, system info, JSON config, audio and text-to-speech.

```python
import pyux

pyux.banner("PYUX")
print(pyux.rainbow("Hello, colorful terminal!", force=True))
pyux.loadingbar2("Loading", duration=2, color="cyan")
```

It is a utility collection, not a replacement for Python or for dedicated frameworks.

## Highlights

- 🌈 **Colors:** single-color and rainbow text, color-support detection, 256-color palette
- 🧱 **Text graphics:** FIGlet banners, boxes, separators
- 📐 **Layout:** center/left/right, wrapping, scrolling marquee
- ⏳ **Progress:** three loading-bar styles, date, time, live clock
- 🧠 **System info:** platform, Python, memory, CPU, disk, environment
- ⚙️ **Config:** persistent JSON settings with validation and env overrides
- 🔊 **Audio & TTS:** sound playback, volume control, gTTS speech
- 🧩 **Extensible:** Custom Function System (CFS), built-in help, user panel

## Installation

Requires **Python 3.10+**.

> ℹ️ Pyux is **not on PyPI yet**, and the name `pyux` on PyPI belongs to a different project. Do not run `pip install pyux`.

1. Download `pyux-1.2.1-py3-none-any.whl` from the repository's **Releases** page.
2. Install it:

```bash
python -m pip install ./pyux-1.2.1-py3-none-any.whl
python -c "import pyux; print(pyux.__version__)"   # 1.2.1
```

Dependencies (`pyfiglet`, `textual`, `pygame`, `blessed`, `rich`, `questionary`, `gTTS`) are installed automatically by `pip`.

## Quick examples

### Banners, boxes and colors
```python
import pyux

pyux.banner("PYUX", font="slant", char="=")
pyux.box("Welcome to Pyux", padding=1, border="+")
print(pyux.colorize("Success", "green", force=True))
```
`banner()`, `separator()` and layout helpers print and return their output. `colorize()` and `rainbow()` only return a string, so wrap them in `print()`.

### Typing effect, layout and progress
```python
pyux.slowprint("Typing effect...", delay=0.04)
pyux.center("Centered title")
pyux.marquee("Pyux — Python Utility Experience", repeat=2)
pyux.loadingbar3("Finishing", duration=2, success_text="Done!")
```

### System information
```python
pyux.platform_info(); pyux.python_info(); pyux.memory_info()
pyux.cpu_info(); pyux.disk_info("."); pyux.environment(show_values=False)
```

### Configuration
```python
pyux.set_config("audio.volume", 0.6)
print(pyux.get_config()["audio"]["volume"])
print(pyux.config_path())          # ~/.pyux/ by default (override with PYUX_HOME)
```
Env overrides: `PYUX_TTS_LANGUAGE`, `PYUX_AUDIO_VOLUME` (0.0–1.0).

### Audio and speech
```python
pyux.volume(0.7)
pyux.play_sound("assets/click.wav")
pyux.speak("Hello from Pyux!", lang="en")          # gTTS needs internet
pyux.speak("Merhaba!", lang="tr", save_to="speech.mp3")
pyux.stop_music()
```

### Built-in help
```python
pyux.help()                 # list topics
pyux.help("rainbow")        # details of one function
pyux.help(search="color")   # search
pyux.help_menu()            # interactive menu
```

## Advanced features

**Custom Function System (CFS)** discovers functions from `.py` files and exposes them as `pyux.<name>`.

```python
# pyux/user_functions/greetings.py
def greet(name="developer"):
    return f"Hello, {name}! Welcome to Pyux."
```
```python
import pyux
print(pyux.greet("Ada"))
print(pyux.list_user_functions())
pyux.refresh_cfs()          # after editing a loaded file
```
CFS also reads `functions/` inside `PYUX_HOME` (default `~/.pyux/functions/`). Use `pyux.user_panel()` or `pyux.userp()` for the interactive panels.

**JSONSystemShutdown (JSS)** stores on/off switches in `shutdown.json` for infrastructure parts (audio, CFS, runner, help, TUI) and for individual scripts. It is not an OS shutdown tool and not a sandbox.

```python
pyux.jss_status()
pyux.jss_set_enabled("audio", False)
pyux.jss_set_file_enabled("./scripts/example.py", False)
```

**Script runner:** `pyux.run("scripts/example.py")` runs a file as `__main__` and returns its namespace.

## ⚠️ Security notes

- CFS imports and executes custom Python files in the current process. Only add code you trust.
- `pyux.run()` is **not a sandbox**. Never run untrusted scripts.
- `environment(show_values=True)` masks secret-like names, but this is not guaranteed detection. Use `show_values=False` to hide values entirely.

## Known limitations

- Nested `colorize()` / `rainbow()` output is not guaranteed in 1.2.1 (reset codes).
- Audio depends on Pygame, SDL_mixer and an audio device.
- Text-to-speech (gTTS) needs an internet connection.
- `banner()` converts text to ASCII, so some characters may be replaced.

## API reference

<details>
<summary>Show all functions</summary>

| Function | Purpose |
|---|---|
| `run(path)` | Run a Python script as `__main__` |
| `banner`, `box`, `separator`, `reverse` | Text graphics |
| `colorize`, `rainbow`, `supports_color`, `ansicolor` | ANSI colors |
| `fastprint`, `slowprint`, `cls` | Terminal output |
| `center`, `left`, `right`, `wrap`, `marquee` | Text layout |
| `loadingbar1/2/3` | Progress bars |
| `date`, `time`, `livetime` | Date and time |
| `platform_info`, `python_info`, `memory_info`, `cpu_info`, `disk_info`, `environment` | System info |
| `get_config`, `set_config`, `reset_config`, `config_path` | Configuration |
| `list_user_functions`, `refresh_cfs`, `userp`, `user_panel` | CFS and panels |
| `help`, `help_menu` | Help system |
| `play_sound`, `volume`, `stop_music`, `speak` | Audio and speech |
| `jss_status`, `jss_set_enabled`, `jss_set_file_enabled` | JSS |
| `christmas(path=None)` | Bundled Christmas demo |

Use `pyux.help("function_name")` for exact parameters.
</details>

<details>
<summary>Package structure</summary>

```text
pyux/
├── __init__.py
├── configuration/   (default.json, pyux_help.json)
├── functions/       (ansi_tools, audio, christmas/, colors, datetime_tools,
│                     help_tools, loading, speech, terminal, text_layout, text_tools)
├── system/          (cfs, config, editor, jss, otodef, runner,
│                     system_info, tui, userp)
└── user_functions/  (rainbow.py)
```
</details>

## 🤝 Contributing

1. ⭐ Star the repo if Pyux is useful to you.
2. 🐛 Open an issue with steps to reproduce.
3. 💡 Suggest new utilities.
4. 🔧 Send a focused pull request.
5. 📚 Improve docs and examples.

🔗 GitHub: <https://github.com/GalaxyRed0/FuncPy> · 📸 Instagram: <https://www.instagram.com/pyux_official/>

## 📜 License

MIT. See [`LICENSE`](LICENSE).

---

<a id="türkçe"></a>
# 🇹🇷 Türkçe

## Pyux nedir?

Pyux (Python Utility Experience), komut satırı uygulamalarında sürekli yeniden yazdığın yardımcıları tek pakette toplar: ANSI renkler, FIGlet banner, ilerleme çubukları, metin düzeni, sistem bilgisi, JSON yapılandırma, ses ve metin seslendirme.

```python
import pyux

pyux.banner("PYUX")
print(pyux.rainbow("Renkli terminal!", force=True))
pyux.loadingbar2("Yükleniyor", duration=2, color="cyan")
```

Python'ın veya özel amaçlı framework'lerin yerine geçmez; yardımcı fonksiyonlar koleksiyonudur.

## Öne çıkanlar

- 🌈 **Renkler:** tek renk ve rainbow metin, renk desteği algılama, 256 renk paleti
- 🧱 **Metin grafikleri:** FIGlet banner, kutu, ayraç
- 📐 **Düzen:** ortala/sola/sağa, satır kaydırma, kayan yazı
- ⏳ **İlerleme:** üç yükleme çubuğu stili, tarih, saat, canlı saat
- 🧠 **Sistem bilgisi:** platform, Python, bellek, CPU, disk, ortam
- ⚙️ **Yapılandırma:** doğrulamalı kalıcı JSON ayarları ve ortam değişkeni geçersiz kılmaları
- 🔊 **Ses ve TTS:** ses çalma, ses düzeyi, gTTS ile konuşma
- 🧩 **Genişletilebilir:** Custom Function System (CFS), yerleşik yardım, kullanıcı paneli

## Kurulum

**Python 3.10+** gerekir.

> ℹ️ Pyux henüz **PyPI'da yok** ve PyPI'daki `pyux` adı farklı bir projeye ait. `pip install pyux` kullanma.

1. Deponun **Releases** sayfasından `pyux-1.2.1-py3-none-any.whl` dosyasını indir.
2. Kur:

```bash
python -m pip install ./pyux-1.2.1-py3-none-any.whl
python -c "import pyux; print(pyux.__version__)"   # 1.2.1
```

Bağımlılıklar (`pyfiglet`, `textual`, `pygame`, `blessed`, `rich`, `questionary`, `gTTS`) `pip` ile otomatik yüklenir.

## Hızlı örnekler

```python
import pyux

# Banner, kutu, renk
pyux.banner("PYUX", font="slant", char="=")
pyux.box("Pyux'e hoş geldin", padding=1, border="+")
print(pyux.colorize("Başarılı", "green", force=True))

# Yazma efekti, düzen, ilerleme
pyux.slowprint("Yazma efekti...", delay=0.04)
pyux.center("Ortalanmış başlık")
pyux.loadingbar3("Tamamlanıyor", duration=2, success_text="Bitti!")

# Sistem bilgisi ve yapılandırma
pyux.cpu_info()
pyux.set_config("tts.language", "tr")

# Ses
pyux.speak("Merhaba dünya!", lang="tr")    # gTTS internet ister
```

`banner()`, `separator()` ve düzen fonksiyonları çıktıyı yazdırır ve döndürür. `colorize()` ve `rainbow()` yalnızca metin döndürür; göstermek için `print()` kullan.

Yardım için: `pyux.help()`, `pyux.help("rainbow")`, `pyux.help(search="color")`, `pyux.help_menu()`.

## Gelişmiş özellikler

**CFS:** `pyux/user_functions/` içindeki (veya `~/.pyux/functions/`) `.py` dosyalarındaki fonksiyonları `pyux.<ad>` olarak kullanılabilir yapar.

```python
# pyux/user_functions/greetings.py
def greet(name="developer"):
    return f"Merhaba, {name}!"
```
```python
print(pyux.greet("Ada"))
pyux.refresh_cfs()   # yüklenmiş dosyayı değiştirdikten sonra
```

**JSS:** `shutdown.json` ile ses, CFS, runner, help ve TUI gibi bileşenleri ve belirli betikleri açıp kapatır. İşletim sistemini kapatmaz, sandbox değildir.

**Betik çalıştırıcı:** `pyux.run("scripts/example.py")`

## ⚠️ Güvenlik notları

- CFS, özel Python dosyalarını mevcut süreçte çalıştırır. Yalnızca güvendiğin kodu ekle.
- `pyux.run()` **sandbox değildir**. Güvenmediğin betikleri çalıştırma.
- `environment(show_values=True)` gizli görünen adları maskeler ama tam garanti vermez. Değerleri hiç göstermemek için `show_values=False` kullan.

## Bilinen sınırlar

- 1.2.1'de iç içe `colorize()` / `rainbow()` garanti edilmez.
- Ses; Pygame, SDL_mixer ve bir ses cihazına bağlıdır.
- gTTS ile konuşma internet gerektirir.
- `banner()` metni ASCII'ye çevirir; bazı karakterler değişebilir.

## 🤝 Katkıda bulun

1. ⭐ Faydalı bulursan depoya yıldız ver.
2. 🐛 Hata için yeniden üretme adımlarıyla issue aç.
3. 💡 Yeni özellik öner.
4. 🔧 Odaklı bir pull request gönder.
5. 📚 Dokümantasyonu ve örnekleri geliştir.

🔗 GitHub: <https://github.com/GalaxyRed0/FuncPy> · 📸 Instagram: <https://www.instagram.com/pyux_official/>

## 📜 Lisans

MIT. Bkz. [`LICENSE`](LICENSE).

---

<p align="center">💜 <strong>Pyux — Code with creativity. Build with simplicity.</strong></p>
