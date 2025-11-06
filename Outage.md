# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![outage before](https://github.com/user-attachments/assets/5abbff12-29da-4ef1-b3e0-31e138ee9850)

# Incident Configuration
```yaml
type: data-outage-data
configuration:
  absolute_magnitude: 20
  impacted_measurement: views
  impacted_metadata_predicate:
  - column_name: creatorEmail
    value: david24@example.net
  timestamp_column: timestamp
  start_timestamp: '2020-08-12 09:00:00'
  end_timestamp: '2020-08-13 09:00:00'
```

# Output
![outage after](https://github.com/user-attachments/assets/9da47329-a08b-4abb-ad9b-78317fe094d6)

