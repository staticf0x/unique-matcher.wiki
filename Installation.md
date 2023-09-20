# Windows

## Download the latest release

Go to [Releases](https://github.com/staticf0x/unique-matcher/releases) and download the latest version installer.

## Install Tesseract OCR

- Download and install https://github.com/UB-Mannheim/tesseract/wiki#tesseract-installer-for-windows
- You don't have to check any extra scripts or languages
- Add Tesseract to PATH

![env_var_1](https://github.com/staticf0x/unique-matcher/assets/44530786/043da275-048c-4360-9945-2d5b85e881f0)

![env_var_2](https://github.com/staticf0x/unique-matcher/assets/44530786/9834284a-0a55-465d-bcf8-4eb24f96f04c)

![env_var_3](https://github.com/staticf0x/unique-matcher/assets/44530786/81bdfffe-9f38-415d-9aab-6ec9cc5ee1ad)

## Install AutoHotKey

Download AHK v2 from the [official website](https://www.autohotkey.com/).

## Start the AHK shortcut

Run **UniqueMatcher.exe**, which generates a script for AHK and then use *File > Start AHK script*. The default shortcut is <kbd>Win</kbd>+<kbd>s</kbd> to make a screenshot in-game, you can change it using *Edit > Change screenshot shortcut*.

# Linux

You need Python 3.11+ and [Poetry](https://github.com/python-poetry/poetry).

1. Install poetry: `pip3 install --user poetry` (or any other way depending on your system)
2. Install project dependencies: `poetry install`
3. Enter Poetry shell: `poetry shell` or run the app: `poetry run python3 main.py`

## Tesseract

This program requires `tesseract` to be available at your system.
Refer to the [official installation guide](https://tesseract-ocr.github.io/tessdoc/Installation.html) to install it.

On Fedora, just run `sudo dnf install tesseract`.

## Setup screenshotting

This is very individual, but generally: add a global shortcut (most desktop environments should allow you to do this) that will take a screenshot and save it into the Unique Matcher's `data/queue` folder. This can be done using `gnome-screenshot`, `scrot` or any tool you use.

You can optionally use the Rust tool included in the project. Go into `screen` folder and run:
- `cargo build --release`
- `cp target/release/screen ../` (the binary must be where `pyproject.toml` and the `data` folder is)

and then setup your shortcut to `(cd ~/path/to/unique-matcher && ./screen)`.

> **NOTE**: On Gnome/Wayland you'll have to endure the constant flash effect during screenshotting
until [this](https://gitlab.gnome.org/GNOME/gnome-shell/-/issues/3866) is implemented.