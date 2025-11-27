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

## Questions and Answers
| # | Coverage | Question | Expected Answer | SQL Query |
|---|----------|----------|-----------------|-----------|
| 1 | Full | Verify starting comment value equals 44 for david24@example.net Technology posts last Tuesday afternoon | Yes, the starting comment value equals exactly 44.0 for david24@example.net's Technology posts during the specified afternoon period on August 12th, 2020. | `SELECT ABS((SELECT comments FROM dataset WHERE creatorEmail = 'david24@example.net' AND genre = 'Technology' AND timestamp BETWEEN '2020-08-12 12:00:00' AND '2020-08-12 18:00:00' ORDER BY timestamp ASC LIMIT 1) - 44.0) < 0.001` |
| 2 | Full | Did david24@example.net's most recent Technology post on August 12th afternoon have exactly 50 comments? | Yes, the most recent Technology post by david24@example.net on August 12th afternoon had exactly 50 comments. | `SELECT ABS((SELECT comments FROM dataset WHERE creatorEmail = 'david24@example.net' AND genre = 'Technology' AND timestamp BETWEEN '2020-08-12 12:00:00' AND '2020-08-12 18:00:00' ORDER BY timestamp DESC LIMIT 1) - 50) < 0.001` |
| 3 | None | Check if Kathleen's first cooking post from that August weekend had about 44 comments | No, Kathleen's first cooking post from that time period did not have about 44 comments. | `SELECT ABS((SELECT comments FROM dataset WHERE creatorEmail = 'kathleenware@example.com' AND genre = 'Cooking' AND timestamp BETWEEN '2020-08-10 01:34:41' AND '2020-08-11 06:47:20' ORDER BY timestamp ASC LIMIT 1) - 44.0) < 0.001` |
| 4 | None | Was the comment count close to 44 for the first cooking post by kathleenware@example.com during August 10-11 2020? | No, the comment count was not close to 44 for the first cooking post by kathleenware@example.com during that time period. | `SELECT ABS((SELECT comments FROM dataset WHERE creatorEmail = 'kathleenware@example.com' AND genre = 'Cooking' AND timestamp BETWEEN '2020-08-10 01:34:41' AND '2020-08-11 06:47:20' ORDER BY timestamp ASC LIMIT 1) - 44.0) < 0.001` |