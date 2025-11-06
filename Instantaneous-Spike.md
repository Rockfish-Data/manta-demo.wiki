# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![spike before](https://github.com/user-attachments/assets/ceabf7ec-8e74-4a4c-a687-53558e33f58c)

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
![spike after](https://github.com/user-attachments/assets/9e21fab5-d40f-45a7-99bb-28484a20a8fc)

