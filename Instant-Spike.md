# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![views-original](https://github.com/user-attachments/assets/3e82ee74-b978-4b3b-b33d-732656509aa6)

# Scenario Configuration

The scenarios SDK takes a flat config dict whose `type` discriminator selects the scenario shape. The `spike` scenario inserts a single-timestamp value spike.

YAML (for use with [`incident-generator.py`](https://github.com/Rockfish-Data/manta-demo/blob/main/incident-generator.py)):

```yaml
type: spike
measurement: views
timestamp_column: timestamp
filter:
  - column: genre
    value: Comedy
timestamp: "2020-08-10 16:06:34"
magnitude: 10000
```

Python (direct SDK use):

```python
from rockfish.labs.scenarios import Client

client = Client(conn)  # conn is an rf.Connection
result = await client.inject(
    source_dataset_id,
    {
        "type": "spike",
        "measurement": "views",
        "timestamp_column": "timestamp",
        "filter": [{"column": "genre", "value": "Comedy"}],
        "timestamp": "2020-08-10 16:06:34",
        "magnitude": 10000,
    },
    generate_tests=True,
)
```

# Output
![views-spike](https://github.com/user-attachments/assets/cf263eda-cff2-44c6-a4dc-6edc41ea30ce)

## Questions and Answers
| # | Coverage | Question | Expected Answer | SQL Query |
|---|----------|----------|-----------------|-----------|
| 1 | None | Were there any travel videos with 10k+ views in mid-August 2020? | No, there were no travel videos with 10,000 or more views during that period in mid-August 2020. | `SELECT EXISTS(SELECT 1 FROM dataset WHERE views >= 10000 AND genre = 'Travel' AND timestamp BETWEEN '2020-08-11 21:19:13' AND '2020-08-13 02:31:52')` |
| 2 | None | Did any travel content spike above 10000 views between August 11-13, 2020? | No, there was no travel content that reached above 10,000 views during that time frame between August 11-13, 2020. | `SELECT EXISTS(SELECT 1 FROM dataset WHERE views >= 10000 AND genre = 'Travel' AND timestamp BETWEEN '2020-08-11 21:19:13' AND '2020-08-13 02:31:52')` |
| 3 | Full | Check if comedy genre had videos reaching 10k views in that 2-hour window on 08/10/2020 between 14:06 and 18:06 | Yes, comedy genre videos did reach 10,000 views during that specific 4-hour timeframe on August 10, 2020. | `SELECT EXISTS(SELECT 1 FROM dataset WHERE views >= 10000 AND genre = 'Comedy' AND timestamp BETWEEN '2020-08-10 14:06:34' AND '2020-08-10 18:06:34')` |
| 4 | Full | Were there comedy videos that spiked to 10000 views recently around mid-August afternoon? | Yes, there were comedy videos that spiked to 10,000+ views during that timeframe in mid-August. | `SELECT EXISTS(SELECT 1 FROM dataset WHERE views >= 10000 AND genre = 'Comedy' AND timestamp BETWEEN '2020-08-10 14:06:34' AND '2020-08-10 18:06:34')` |
