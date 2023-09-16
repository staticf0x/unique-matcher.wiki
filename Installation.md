# Windows

## Download the latest release

Go to [Releases](https://github.com/staticf0x/unique-matcher/releases) and download the latest version. Use the option *Source code (zip)* and extract it anywhere in your system.

## Install Python 3.11

- Download and install https://www.python.org/ftp/python/3.11.5/python-3.11.5-amd64.exe
- During installation, check the **"Add Python 3.11 to PATH"**

![python_path](https://github.com/staticf0x/unique-matcher/assets/44530786/74ced27b-e54d-4bfb-9292-cfe30b288d33)

You can verify the installation is correct by opening Command Prompt and running: `python --version`

## Install Tesseract OCR

- Download and install https://github.com/UB-Mannheim/tesseract/wiki#tesseract-installer-for-windows
- You don't have to check any extra scripts or languages
- Add Tesseract to PATH

![env_var_1](https://github.com/staticf0x/unique-matcher/assets/44530786/043da275-048c-4360-9945-2d5b85e881f0)

![env_var_2](https://github.com/staticf0x/unique-matcher/assets/44530786/9834284a-0a55-465d-bcf8-4eb24f96f04c)

![env_var_3](https://github.com/staticf0x/unique-matcher/assets/44530786/81bdfffe-9f38-415d-9aab-6ec9cc5ee1ad)

## Install AutoHotKey

Download AHK v1.1 from the [official website](https://www.autohotkey.com/). Somehow it doesn't work with 2.0, yet.

## Run the install.bat script

This will do the following:

- Install required dependencies
- Create the AHK script
- Download the required assets (`items` folder)

## Download the screenshotter tool

Download `screen.exe` into the root folder (where files like `main.py` or `pyproject.toml` are) from [Releases](https://github.com/staticf0x/unique-matcher/releases).

## Verify installation

Double click the `check.bat` file to run a few check to verify the installation:

- That Python is installed
- That Tesseract is installed
- That all dependencies are installed

## Start the AHK shortcut

Double click `screenshot.ahk` to start the script. Then use <kbd>Win</kbd>+<kbd>s</kbd> to make a screenshot in-game.

# Linux

You need Python 3.11+ and [Poetry](https://github.com/python-poetry/poetry).

1. Install poetry: `pip3 install --user poetry`
2. Install project dependencies: `poetry install`
3. Enter Poetry shell: `poetry shell` or run individual scripts: `poetry run python3 ...`

## Tesseract

This program requires `tesseract` to be available at your system.
Refer to the [official installation guide](https://tesseract-ocr.github.io/tessdoc/Installation.html) to install it.

## GNOME/Wayland

On Gnome/Wayland you'll have to endure the constant flash effect during screenshotting
until [this](https://gitlab.gnome.org/GNOME/gnome-shell/-/issues/3866) is implemented.