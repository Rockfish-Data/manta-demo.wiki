# Given Data Set

[Youtube Video Analytics](https://github.com/Rockfish-Data/experiments/blob/main/non_ml/data/youtube_video_analytics.csv)

![ramp before](https://github.com/user-attachments/assets/62b851ed-da1a-4063-a920-57a73ef797a0)

# Incident Configuration
```yaml
type: value-ramp-data
configuration:
  end_absolute_magnitude: 50
  slope: 0.5
  impacted_measurement: "comments"
  impacted_metadata_predicate:
    - column_name: "creatorEmail"
      value: "david24@example.net"
    - column_name: "genre"
      value: "Technology"
  timestamp_column: "timestamp"
  start_timestamp: "2020-08-12 12:00:00"
  end_timestamp: "2020-08-12 18:00:00"
```

# Output
![ramp after](https://github.com/user-attachments/assets/c5b965c3-a64c-4b22-8cee-5298ca6186ee)

