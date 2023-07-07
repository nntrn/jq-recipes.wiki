## Flatten

```jq
map([ leaf_paths as $path | { 
  "key": ($path | join("_") | gsub("[^a-zA-Z_]+";"") | gsub("__";"_")),
  "value": getpath($path)
}] | from_entries)
```

> **Note**
> Example using NFL drives
>
> `NFL_DRIVES=https://sports.core.api.espn.com/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/drives/4012201811`
>


* **Before**:
  ```console
  $ curl -s "$NFL_DRIVES" | jq '.plays.items|.[0:1]' > plays.json
  $ cat plays.json
  ```
  <details><summary>Output</summary>

  ```json
  [
    {
      "$ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/plays/40122018139",
      "id": "40122018139",
      "sequenceNumber": "3900",
      "type": {
        "id": "53",
        "text": "Kickoff",
        "abbreviation": "K"
      },
      "text": "J.Tucker kicks 65 yards from BLT 35 to end zone, Touchback.",
      "shortText": "Justin Tucker 65 Yrd Kickoff, TB",
      "alternativeText": "J.Tucker kicks 65 yards from BLT 35 to end zone, Touchback.",
      "shortAlternativeText": "Justin Tucker 65 Yrd Kickoff, TB",
      "awayScore": 0,
      "homeScore": 0,
      "period": {
        "number": 1
      },
      "clock": {
        "value": 900,
        "displayValue": "15:00"
      },
      "scoringPlay": false,
      "priority": false,
      "scoreValue": 0,
      "modified": "2020-09-20T20:25Z",
      "team": {
        "$ref": "/v2/sports/football/leagues/nfl/seasons/2020/teams/34"
      },
      "participants": [
        {
          "athlete": {
            "$ref": "/v2/sports/football/leagues/nfl/seasons/2020/athletes/15683"
          },
          "position": {
            "$ref": "/v2/sports/football/leagues/nfl/positions/22"
          },
          "statistics": {
            "$ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/competitors/33/roster/15683/statistics/0"
          },
          "stats": [
            {
              "name": "kickoffs",
              "displayName": "Kickoffs",
              "shortDisplayName": "K",
              "description": "The number of kickoffs taken.",
              "abbreviation": "K",
              "value": 8,
              "displayValue": "8"
            },
            {
              "name": "touchbacks",
              "displayName": "Touchbacks",
              "shortDisplayName": "TB",
              "description": "The number of kickoffs that result in touchbacks.",
              "abbreviation": "TB",
              "value": 7,
              "displayValue": "7"
            },
            {
              "name": "touchbackPct",
              "displayName": "Touchback Percentage",
              "shortDisplayName": "TB%",
              "description": "The percentage of kickoffs that are touchbacks.",
              "abbreviation": "TB%",
              "value": 87.5,
              "displayValue": "88"
            }
          ],
          "order": 1,
          "type": "kicker"
        }
      ],
      "probability": {
        "$ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/probabilities/40122018139"
      },
      "wallclock": "2020-09-20T20:25:25Z",
      "drive": {
        "$ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/drives/4012201811"
      },
      "start": {
        "down": 0,
        "distance": 0,
        "yardLine": 65,
        "yardsToEndzone": 65,
        "team": {
          "$ref": "/v2/sports/football/leagues/nfl/seasons/2020/teams/33"
        }
      },
      "end": {
        "down": 1,
        "distance": 10,
        "yardLine": 25,
        "yardsToEndzone": 75,
        "downDistanceText": "1st & 10 at HOU 25",
        "shortDownDistanceText": "1st & 10",
        "possessionText": "HOU 25",
        "team": {
          "$ref": "/v2/sports/football/leagues/nfl/seasons/2020/teams/34"
        }
      },
      "statYardage": 0
    }
  ]
  ```

  </details><br>

* **After**:

  ```console
  $ jq 'map([ leaf_paths as $path | { "key": ($path | join("_") | gsub("[^a-zA-Z_]+";"") | gsub("__";"_")), "value": getpath($path) }] | from_entries)' plays.json
  ```
  <details><summary>Output</summary>

  ```json
  [
    {
      "ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/plays/40122018139",
      "id": "40122018139",
      "sequenceNumber": "3900",
      "type_id": "53",
      "type_text": "Kickoff",
      "type_abbreviation": "K",
      "text": "J.Tucker kicks 65 yards from BLT 35 to end zone, Touchback.",
      "shortText": "Justin Tucker 65 Yrd Kickoff, TB",
      "alternativeText": "J.Tucker kicks 65 yards from BLT 35 to end zone, Touchback.",
      "shortAlternativeText": "Justin Tucker 65 Yrd Kickoff, TB",
      "awayScore": 0,
      "homeScore": 0,
      "period_number": 1,
      "clock_value": 900,
      "clock_displayValue": "15:00",
      "scoreValue": 0,
      "modified": "2020-09-20T20:25Z",
      "team_ref": "/v2/sports/football/leagues/nfl/seasons/2020/teams/34",
      "participants_athlete_ref": "/v2/sports/football/leagues/nfl/seasons/2020/athletes/15683",
      "participants_position_ref": "/v2/sports/football/leagues/nfl/positions/22",
      "participants_statistics_ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/competitors/33/roster/15683/statistics/0",
      "participants_stats_name": "touchbackPct",
      "participants_stats_displayName": "Touchback Percentage",
      "participants_stats_shortDisplayName": "TB%",
      "participants_stats_description": "The percentage of kickoffs that are touchbacks.",
      "participants_stats_abbreviation": "TB%",
      "participants_stats_value": 87.5,
      "participants_stats_displayValue": "88",
      "participants_order": 1,
      "participants_type": "kicker",
      "probability_ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/probabilities/40122018139",
      "wallclock": "2020-09-20T20:25:25Z",
      "drive_ref": "/v2/sports/football/leagues/nfl/events/401220181/competitions/401220181/drives/4012201811",
      "start_down": 0,
      "start_distance": 0,
      "start_yardLine": 65,
      "start_yardsToEndzone": 65,
      "start_team_ref": "/v2/sports/football/leagues/nfl/seasons/2020/teams/33",
      "end_down": 1,
      "end_distance": 10,
      "end_yardLine": 25,
      "end_yardsToEndzone": 75,
      "end_downDistanceText": "1st & 10 at HOU 25",
      "end_shortDownDistanceText": "1st & 10",
      "end_possessionText": "HOU 25",
      "end_team_ref": "/v2/sports/football/leagues/nfl/seasons/2020/teams/34",
      "statYardage": 0
    }
  ]
  ```

  </details>


