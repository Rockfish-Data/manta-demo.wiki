# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![views-sustained before](https://github.com/user-attachments/assets/8cfb8fe2-e963-4279-9bff-0c98120e8500)

# Incident Configuration
```yaml
type: sustained-magnitude-change-data
configuration:
  delta_magnitude: 500
  impacted_measurement: likes
  impacted_metadata_predicate:
  - column_name: genre
    value: Science
  timestamp_column: timestamp
  start_timestamp: '2020-08-17 17:00:00'
  end_timestamp: '2020-08-17 22:00:00'
```

# Output
![views-sustained after](https://github.com/user-attachments/assets/954eaada-ed8d-47ce-86a2-b8bfeae9fc90)

