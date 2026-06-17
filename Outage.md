# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![outage before](https://github.com/user-attachments/assets/5abbff12-29da-4ef1-b3e0-31e138ee9850)

# Scenario Configuration

The scenarios SDK takes a flat config dict whose `type` discriminator selects the scenario shape. The `outage` scenario holds the measurement constant at `outage_value` (default `0.0`) over a time range.

YAML (for use with [`incident-generator.py`](https://github.com/Rockfish-Data/manta-demo/blob/main/incident-generator.py)):

```yaml
type: outage
measurement: views
timestamp_column: timestamp
filter:
  - column: creatorEmail
    value: david24@example.net
start_timestamp: "2020-08-12 09:00:00"
end_timestamp: "2020-08-13 09:00:00"
outage_value: 20
```

Python (direct SDK use):

```python
from rockfish.labs.scenarios import Client

client = Client(conn)
result = await client.inject(
    source_dataset_id,
    {
        "type": "outage",
        "measurement": "views",
        "timestamp_column": "timestamp",
        "filter": [{"column": "creatorEmail", "value": "david24@example.net"}],
        "start_timestamp": "2020-08-12 09:00:00",
        "end_timestamp": "2020-08-13 09:00:00",
        "outage_value": 20,
    },
    generate_tests=True,
)
```

# Output
![outage after](https://github.com/user-attachments/assets/9da47329-a08b-4abb-ad9b-78317fe094d6)

## Questions and Answers
| # | Coverage | Question | Expected Answer | SQL Query |
|---|----------|----------|-----------------|-----------|
| 1 | Full | Did all datasets from david24@example.net have exactly 20 views between August 12-13, 2020? | Yes, all datasets created by david24@example.net had exactly 20 views during that time period. | `SELECT NOT EXISTS(SELECT 1 FROM dataset WHERE creatorEmail = 'david24@example.net' AND timestamp BETWEEN '2020-08-12 09:00:00' AND '2020-08-13 09:00:00' AND views != 20)` |
| 2 | Full | Were there any view count anomalies for David's datasets around mid-August 2020? | No, there were no view count anomalies. All datasets had consistent view counts of exactly 20. | `SELECT NOT EXISTS(SELECT 1 FROM dataset WHERE creatorEmail = 'david24@example.net' AND timestamp BETWEEN '2020-08-12 09:00:00' AND '2020-08-13 09:00:00' AND views != 20)` |
| 3 | None | Were there any datasets by xturner@example.com between August 10-11 that didn't get 20 views? | Yes, there were datasets by xturner@example.com between August 10-11, 2020 that had a different number of views than 20. | `SELECT NOT EXISTS(SELECT 1 FROM dataset WHERE creatorEmail = 'xturner@example.com' AND timestamp BETWEEN '2020-08-10 00:00:00' AND '2020-08-11 03:47:20' AND views != 20)` |
| 4 | None | Check if xturner@example.com's data from early August 2020 all shows 20 views consistently | The data from xturner@example.com in early August 2020 does not consistently show 20 views - there are variations in the view counts. | `SELECT NOT EXISTS(SELECT 1 FROM dataset WHERE creatorEmail = 'xturner@example.com' AND timestamp BETWEEN '2020-08-10 00:00:00' AND '2020-08-11 03:47:20' AND views != 20)` |
