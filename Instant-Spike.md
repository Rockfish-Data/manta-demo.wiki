# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![views-original](https://github.com/user-attachments/assets/3e82ee74-b978-4b3b-b33d-732656509aa6)

# Incident Configuration
```yaml
type: instantaneous-spike-data
configuration:
  absolute_magnitude: 10000
  impacted_measurement: views
  impacted_metadata_predicate:
  - column_name: genre
    value: Comedy
  timestamp_column: timestamp
  timestamp: '2020-08-10 16:06:34'
```

# Output
![views-spike](https://github.com/user-attachments/assets/cf263eda-cff2-44c6-a4dc-6edc41ea30ce)
