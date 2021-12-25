#  GetUserDetails
```GET https://api.stntrading.eu/GetUserDetails/v1?apikey={apikey}&steamid={steamid}```

## Example Response
### Success

```
{
  "success": 1,
  "result": {
    "user": {
      "registered_on": "2020-09-16",
      "trades_performed": 4318,
      "profile_text": "",
      "rank": {
        "name": "Banned",
        "color": "#FF0000"
      },
      "currently_banned": 1,
      "ban_details": {
        "reason": "Unusual trading activity",
        "is_permanent": 0,
        "expires_on": 1640995380
      }
    }
  }
}
```

### Failure
```
{
  "success": 0,
  "error": "No API Key provided"
}
```

### Notes
- `ban_details` will be empty if the user has no active bans
- `expires_on` will be `-1` if the ban is permanent
- `user` object doesn't exist if `success` 0 is returned