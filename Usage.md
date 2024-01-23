# Initial setup

## Resolution

Unique Matcher currently supports only resolution of 1920x1080px in fullscreen mode. If you play PoE in windowed mode, the accuracy may decrease. Playing in 1920x1080px windowed mode on larger screen (e.g. 4K) should still work, though the processing speed might be impacted due to loading larger images.

## Socket notches

Using socket notches other than the basic ones will decrease accuracy on socketed items (the more sockets, the lower the accuracy). Even though testing showed that notches are not such a big problem, for the best results use the basic ones.

## Changing the screenshot shortcut

Use the menu option *Edit > Change screenshot shortcut* to configure the shortcut for the AHK script.

# Running the app

## Obtaining screenshots

In the [Installation](https://github.com/staticf0x/unique-matcher/wiki/Installation#start-the-ahk-shortcut) section you should have started the AHK shortcut script. By pressing <kbd>Win</kbd>+<kbd>S</kbd> a new screenshot is put into **data/queue** folder.

![Screenshot from 2023-09-23 18-39-03](https://github.com/staticf0x/unique-matcher/assets/44530786/f4b6101a-477d-46e6-afd2-0804002db33e)

The app processes screenshots from the `data/queue` folder, on success they are placed in `data/done` and on error into `data/errors`.

## Results

Results are saved into a CSV file in `data/results`. The files are named according to the current date and time. If you click the *Create snapshot* button, a new file will be created and used until the app is closed or you click the button again. This is useful to differentiate between several runs/maps/locations.

### Combining results

Since version 0.5.0 you can combine several results CSVs into one. Click on *Results > Combine CSVs* and then check all files you want to combine. Clicking on the file name will display a preview.

![Screenshot from 2023-09-23 18-34-49](https://github.com/staticf0x/unique-matcher/assets/44530786/0e2847a8-539c-467e-9410-202cb18ebc14)

## Logs

In case you find an issue, report it in [Issues](https://github.com/staticf0x/unique-matcher/issues) and include the last log from `data/logs`.

# Factors affecting detection accuracy

## Socket notches

As already mentioned, Socket Notches affect the accuracy. Here you can see the difference:

| Good | Okay | Not so good |
| ---- | ---- | ----------- |
| ![1](https://github.com/staticf0x/unique-matcher/assets/44530786/aa6a9be9-8c0b-44fb-8654-006894d3c9aa) | ![2](https://github.com/staticf0x/unique-matcher/assets/44530786/5733635a-8d23-4c33-9ecc-60d2590e6f8a) | ![3](https://github.com/staticf0x/unique-matcher/assets/44530786/e6d21906-b2e0-4c84-9caf-538e00c1d183) |

## Background noise

> **Note**: This has been fixed in v0.7.0

Since the item image is semi-transparent, you can see what's in the background and so does Unique Matcher. If the item cannot be detected, try moving it somewhere without stuff in background. See different [Maligaro's Cruelty](https://www.poewiki.net/wiki/Maligaro%27s_Cruelty) for example:

| Good | Problematic | Problematic |
| ---- | ----------- | ----------- |
| ![m3](https://github.com/staticf0x/unique-matcher/assets/44530786/43ce4410-57ee-43d1-9e43-1d2e5bd17a7d) | ![m1](https://github.com/staticf0x/unique-matcher/assets/44530786/1da60de1-9fb7-4121-b58d-2c3e896e51fc) | ![m2](https://github.com/staticf0x/unique-matcher/assets/44530786/6a294d3a-eaee-436f-bc0e-a12ee93288df) |

General rule of a thumb is that the more uniform the background, the better the results. This usually affect small items (rings, amulets, ...) and "thin" items (daggers, wands, ...) more than others.

## Daggers and wands with 2-3 sockets

These items are 1x3 in inventory, but if there are 2 or 3 sockets, they obscure the item image. This can result in mis-detected items. See [Taproot](https://www.poewiki.net/wiki/Taproot) for example:

![Taproot_unid](https://github.com/staticf0x/unique-matcher/assets/44530786/78d67127-cab4-4569-836c-4eea8bc8996d)

## Turquoise Amulets

This item base is known to cause issues. If you take a look at [Turquoise Amulets
](https://www.poewiki.net/wiki/Turquoise_Amulet) uniques, [Maligaro's Cruelty](https://www.poewiki.net/wiki/Maligaro%27s_Cruelty) is a bit similar to [Ungil's Harmony](https://www.poewiki.net/wiki/Ungil%27s_Harmony). If this is combined with some background noise, these two can be mis-detected.

## Aliased items

Some items have variants that have the same image. The best example is [Agnerod South](https://www.poewiki.net/wiki/Agnerod_South) and its variants North, West and East. This is impossible for Unique Matcher to distinguish, so it will detect **Agnerod South** every time either variant drops.

## Berek's rings

[Berek's Pass](https://www.poewiki.net/wiki/Berek%27s_Pass), [Berek's Grip](https://www.poewiki.net/wiki/Berek%27s_Grip) and [Berek's Respite](https://www.poewiki.net/wiki/Berek%27s_Respite) are three very similar Two-Stone Rings. In this case a [different method](https://github.com/staticf0x/unique-matcher/wiki/Detection-process#histogram-comparison) is used for identifying those than with other items. But it still might not be 100% accurate, so if one of these drop, please pay attention to the result table to check if they were correctly identified.

| Berek's Pass | Berek's Grip | Berek's Respite |
| ------------ | ------------ | --------------- |
| ![bereks-pass](https://github.com/staticf0x/unique-matcher/assets/44530786/abffb279-b5a4-4397-98a2-cfede7813709) | ![bereks-grip](https://github.com/staticf0x/unique-matcher/assets/44530786/3e0a18a4-8d0e-4725-b0d5-9a7d25047ff4) | ![bereks-respite](https://github.com/staticf0x/unique-matcher/assets/44530786/f1451dfb-a701-4a22-b760-3456f1446585) |


