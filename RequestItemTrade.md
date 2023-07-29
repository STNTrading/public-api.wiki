#  RequestItemTrade
```POST https://api.stntrading.eu/RequestItemTrade/v1```
- `apikey`
- `fullRequest`: QueueRequest parameters

## Example Response
### Success

```
{
    "success": 1,
    "result": {
        "tradeDetails": {
            "id": 7563021,
            "bot": "76561198311345646"
        }
    }
}
```

### Failure
```
{
    "success": 0,
    "error": "Failed to create trade: 'TradeActive'"
}
```