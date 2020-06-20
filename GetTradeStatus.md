#  GetTradeStatus
```GET https://api.stntrading.eu/GetTradeStatus/v1?apikey={apikey}&id={tradeId}```

## Example Response
### Success

```
{
  "success": 1,
  "result": {
    "trade": {
      "state": 2,
      "tradeOfferId": 1407310362
    }
  }
}
```

### Failure
```
{
  "success": 0,
  "error": "No trade found for the 'id' field provided."
}
```

### Status Codes
- `0`: Ready to be sent
- `1`: Sent
- `2`: Completed
- `3`: Confirm pending
- `15`: Cancelled after sending
- `20`: Sending failed