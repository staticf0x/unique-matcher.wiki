## Results

You can obtain these numbers by running by running the Benchmark.

| Data set      | Items | Coverage | Screenshots | Found | Accuracy    |
| ------------- | ----- | -------- | ----------- | ----- | ----------- |
| Elinvynia     | 6     | 1.00%    | 9           | 9     | 100.00%     |
| Krolya        | 131   | 21.76%   | 265         | 264   | 99.62%      |
| gathered      | 553   | 91.86%   | 6312        | 6300  | 99.81%      |
| reported      | 10    | 1.66%    | 17          | 17    | 100.00%     |
| staticf0x     | 52    | 8.64%    | 110         | 110   | 100.00%     |
| staticf0xElin | 126   | 20.93%   | 278         | 278   | 100.00%     |
| **Total**     | 554   | 92.03%   | 6991        | 6978  | **99.81%**  |

Legend:

- `Coverage` column shows how many items from the [database](https://github.com/staticf0x/unique-matcher/blob/master/assets/items.csv) were covered, e.g. if 100 distinct unique items are in the data set (with 601 items in total), the coverage will be 16.6%. The total coverage shows the percentage across all data sets, so that no unique item is counted twice.
- `reported` data set is from all reported issues (either on GitHub or Discord), after fixing the issues and verifying the results
- `gathered` data set comes from screenshots gathered using Unique Matcher during testing, all manually verified
- All other data sets are from individual contributors gathered manually (usually having 1+ unidentified variant and 1+ identified variant)

Notes:

- Only drop-enabled and natural drops are counted
- In the Krolya's data set, there is only one failing screenshot of Maligaro's Cruelty because it has background noise
- Unless otherwise specified, the data is gathered using the latest version of Unique Matcher

## Benchmark

You can run `python3 benchmark.py` to start a benchmark that will
calculate the accuracy of a data set and timing data of the matching.
The tool will let you pick which data set to run. If you pick multiple
data sets, the benchmark will produce the table in the section above.

The data set needs to be located in `tests/test_data/contains` and the structure is as follows:

```
example
└── Bones_of_Ullr
    ├── Screenshot from 2023-08-25 18-02-47.png
    └── Screenshot from 2023-08-25 18-02-52.png
```

## Missing items

The following items are not yet covered in the test data. If you have a screenshot of these **unidentified** and **identified**, please consider [contributing](https://github.com/staticf0x/unique-matcher/wiki/How-to-contribute#test-data-sets) the screenshots to help improve Unique Matcher's accuracy.

| Base                   | Found   | Missing items                                                               |
|------------------------|---------|-----------------------------------------------------------------------------|
| Agate Amulet           | 3/4     | Voll's Devotion                                                             |
| Assassin Bow           | 1/2     | Darkscorn                                                                   |
| Carved Wand            | 1/2     | The Poet's Pen                                                              |
| Cloth Belt             | 5/7     | Sunblast, Bound Fate                                                        |
| Cobalt Jewel           | 1/3     | Dead Reckoning, Unending Hunger                                             |
| Coral Amulet           | 4/5     | Ikiaho's Promise                                                            |
| Crimson Jewel          | 0/5     | Firesong, Bloodnotch, Might of the Meek, Immutable Force, Inspired Learning |
| Ebony Tower Shield     | 1/2     | Tukohama's Fortress                                                         |
| Elegant Round Shield   | 1/2     | The Squire                                                                  |
| Engraved Greatsword    | 0/1     | Rakiata's Dance                                                             |
| Fiend Dagger           | 1/2     | Arakaali's Fang                                                             |
| Fishing Rod            | 0/1     | Reefbane                                                                    |
| Goathide Boots         | 1/2     | Abberath's Hooves                                                           |
| Gold Amulet            | 3/5     | Bisco's Collar, The Ascetic                                                 |
| Grand Mana Flask       | 0/1     | Zerphi's Last Breath                                                        |
| Heavy Belt             | 6/7     | Kaom's Binding                                                              |
| Hellions Paw           | 0/1     | Bloodseeker                                                                 |
| Imperial Bow           | 1/2     | Lioneye's Glare                                                             |
| Imperial Skean         | 1/2     | Divinarius                                                                  |
| Iron Circlet           | 1/2     | Asenath's Mark                                                              |
| Karui Maul             | 0/1     | Marohi Erqi                                                                 |
| Karui Sceptre          | 1/2     | Maata's Teaching                                                            |
| Lacquered Garb         | 1/2     | Cloak of Defiance                                                           |
| Majestic Plate         | 0/1     | Utula's Hunger                                                              |
| Moonstone Ring         | 4/6     | Anathema, Tawhanuku's Timing                                                |
| Murder Mitts           | 2/3     | Thunderfist                                                                 |
| Necromancer Silks      | 1/2     | Fleshcrafter                                                                |
| Paua Amulet            | 1/3     | Atziri's Foible, Defiance of Destiny                                        |
| Prophet Crown          | 2/3     | The Brine Crown                                                             |
| Regicide Mask          | 1/2     | Akoya's Gaze                                                                |
| Riveted Boots          | 0/1     | Ralakesh's Impatience                                                       |
| Sages Robe             | 1/2     | Dialla's Malefaction                                                        |
| Saints Hauberk         | 1/2     | Doryani's Prototype                                                         |
| Sapphire Flask         | 0/1     | Taste of Hate                                                               |
| Siege Axe              | 0/1     | Soul Taker                                                                  |
| Slaughter Knife        | 0/1     | Bino's Kitchen Knife                                                        |
| Spidersilk Robe        | 1/2     | The Covenant                                                                |
| Spine Bow              | 1/2     | Voltaxic Rift                                                               |
| Studded Belt           | 1/2     | Ryslatha's Coil                                                             |
| Titanium Spirit Shield | 0/1     | Rathpith Globe                                                              |
| Two-Point Arrow Quiver | 1/2     | Rigwald's Quills                                                            |
| Two-Stone Ring         | 4/5     | Call of the Brotherhood                                                     |
| Vaal Claw              | 1/2     | Essentia Sanguis                                                            |
| Viridian Jewel         | 5/6     | Ancestral Vision                                                            |