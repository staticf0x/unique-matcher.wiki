## Obtaining test data

Test data are currently hosted outside of this repository due to their size.
A full HD png screenshot is anywhere from 2MB to 4MB, multiply by 100 screenshots,
you get 200MB+ of files.

TODO: Provide links to data sets

## Results

You can obtain these numbers by running by running the Benchmark.

| Data set      | Items | Screenshots | Accuracy    |
| ------------- | ----- | ----------- | ----------- |
| Elinvynia     | 6     | 9           | 100.00%     |
| Krolya        | 136   | 272         | 99.63%      |
| gathered      | 11    | 14          | 100.00%     |
| reported      | 8     | 14          | 100.00%     |
| staticf0x     | 52    | 110         | 100.00%     |
| staticf0xElin | 126   | 278         | 100.00%     |
| **Total**     | 339   | 697         | **99.86%**  |

Legend:

- `reported` data set is from all reported issues (either on GitHub or Discord), after fixing the issues and verifying the results
- `gathered` data set comes from screenshots gathered using Unique Matcher during testing, all manually verified
- All other data sets are from individual contributors gathered manually (usually having 1+ unidentified variant and 1+ identified variant)

## Benchmark

You can run `python3 benchmark.py` to start a benchmark that will
calculate the accuracy of a data set and timing data of the matching.
The tool will let you pick which data set to run. If you pick multiple
data sets, the benchmark will produce the table in the section above.