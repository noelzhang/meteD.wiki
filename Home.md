Welcome to the meteD wiki!
###Entity Design
```
{
  "key": "string(Longitude)+string(Latitude)",
  "properties": {
    "Longitude": "float",
    "Latitude": "float",
    "StreetName": "string",
    "DailyFreeParkingStartTime": "java.util.Date",
    "DailyFreeParkingEndTime": "java.util.Date",
    "HourlyFee": "float",
    "FreeDays": "java.lang.String",
    "IsOccupied": "boolean",
    "OccupiedStartTime": "java.util.Date",
    "OccupiedEndTime": "java.util.Date"
  }
}
```