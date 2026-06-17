# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![views-sustained before](https://github.com/user-attachments/assets/8cfb8fe2-e963-4279-9bff-0c98120e8500)

# Scenario Configuration

The scenarios SDK takes a flat config dict whose `type` discriminator selects the scenario shape. The `shift` scenario applies an additive offset (`delta`) to the measurement over a time range.

YAML (for use with [`incident-generator.py`](https://github.com/Rockfish-Data/manta-demo/blob/main/incident-generator.py)):

```yaml
type: shift
measurement: likes
timestamp_column: timestamp
filter:
  - column: genre
    value: Science
start_timestamp: "2020-08-17 17:00:00"
end_timestamp: "2020-08-17 22:00:00"
delta: 500
```

Python (direct SDK use):

```python
from rockfish.labs.scenarios import Client

client = Client(conn)
result = await client.inject(
    source_dataset_id,
    {
        "type": "shift",
        "measurement": "likes",
        "timestamp_column": "timestamp",
        "filter": [{"column": "genre", "value": "Science"}],
        "start_timestamp": "2020-08-17 17:00:00",
        "end_timestamp": "2020-08-17 22:00:00",
        "delta": 500,
    },
    generate_tests=True,
)
```

# Output
![views-sustained after](https://github.com/user-attachments/assets/954eaada-ed8d-47ce-86a2-b8bfeae9fc90)

## Questions and Answers
| # | Coverage | Question | Expected Answer | SQL Query |
|---|----------|----------|-----------------|-----------|
| 1 | Full | Is the average likes for Science content between 17:00 and 22:00 on 2020-08-17 equal to 500.6? | Yes, the average likes for Science content during that specific time window equals 500.6. | `SELECT ABS((SELECT AVG(likes) FROM dataset WHERE genre = 'Science' AND timestamp BETWEEN '2020-08-17 17:00:00' AND '2020-08-17 22:00:00') - 500.6) < 0.001` |
| 2 | Full | Check if Science genre had exactly 500.6 average likes last evening on August 17th 2020 | Yes, the Science genre had exactly 500.6 average likes during the evening hours of August 17th, 2020. | `SELECT ABS((SELECT AVG(likes) FROM dataset WHERE genre = 'Science' AND timestamp BETWEEN '2020-08-17 17:00:00' AND '2020-08-17 22:00:00') - 500.6) < 0.001` |
| 3 | None | Is the mean likes for Technology content from mid-August 2020 precisely 500.6? | No, the mean likes for Technology content from that mid-August 2020 period is not precisely 500.6. | `SELECT ABS((SELECT AVG(likes) FROM dataset WHERE genre = 'Technology' AND timestamp BETWEEN '2020-08-15 06:34:41' AND '2020-08-16 11:47:20') - 500.6) < 0.001` |
| 4 | None | Does the Technology genre have an average of 500.6 likes between August 15-16, 2020? | No, the Technology genre does not have an average of 500.6 likes during that time period. | `SELECT ABS((SELECT AVG(likes) FROM dataset WHERE genre = 'Technology' AND timestamp BETWEEN '2020-08-15 06:34:41' AND '2020-08-16 11:47:20') - 500.6) < 0.001` |
