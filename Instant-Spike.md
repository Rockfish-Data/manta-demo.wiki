h1. Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

h1. Incident Configuration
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

h1. Output
