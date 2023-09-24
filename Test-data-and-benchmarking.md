## Results

You can obtain these numbers by running by running the Benchmark.
| Data set      | Items | Screenshots | Found | Accuracy    |
| ------------- | ----- | ----------- | ----- | ----------- |
| Elinvynia     | 6     | 9           | 9     | 100.00%     |
| Krolya        | 131   | 265         | 264   | 99.62%      |
| gathered      | 77    | 85          | 85    | 100.00%     |
| reported      | 9     | 15          | 15    | 100.00%     |
| staticf0x     | 52    | 110         | 110   | 100.00%     |
| staticf0xElin | 126   | 278         | 278   | 100.00%     |
| **Total**     | 401   | 762         | 761   | **99.87%**  |

Legend:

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