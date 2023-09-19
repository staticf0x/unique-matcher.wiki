# Initial setup

## Resolution

Unique Matcher currently supports only resolution of 1920x1080px in fullscreen mode. If you play PoE in windowed mode, the matching will likely fail. 

> NOTE: You can optionally force enable other resolutions by setting `OPT_ALLOW_NON_FULLHD` in `unique_matcher/constants.py` to `True`, but you have been warned.

## Socket notches

Using socket notches other than the basic ones will decrease accuracy on socketed items (the more sockets, the lower the accuracy). For best results use the basic ones.

| Good | Okay | Not so good |
| ---- | ---- | ----------- |
| ![1](https://github.com/staticf0x/unique-matcher/assets/44530786/aa6a9be9-8c0b-44fb-8654-006894d3c9aa) | ![2](https://github.com/staticf0x/unique-matcher/assets/44530786/5733635a-8d23-4c33-9ecc-60d2590e6f8a) | ![3](https://github.com/staticf0x/unique-matcher/assets/44530786/e6d21906-b2e0-4c84-9caf-538e00c1d183) |


# Running the app

## Obtaining screenshots

In the [Installation](https://github.com/staticf0x/unique-matcher/wiki/Installation#start-the-ahk-shortcut) section you should have started the AHK shortcut script. By pressing <kbd>Win</kbd>+<kbd>s</kbd> a new screenshot is put into **data/queue** folder.

![2023-09-19_09-29](https://github.com/staticf0x/unique-matcher/assets/44530786/140f9c26-8c53-49c4-bf98-36b4701afdf1)

The app processes screenshots from the `data/queue` folder, on success they are placed in `data/done` and on error into `data/errors`.

## Results

Results are saved into a CSV file in `data/results`. The files are named according to the current date and time. If you click the *Create snapshot* button, a new file will be created and used until the app is closed or you click the button again. This is useful to differentiate between several runs/maps/locations.

## Logs

In case you find an issue, report it in [Issues](https://github.com/staticf0x/unique-matcher/issues) and include the last log from `data/logs`.
