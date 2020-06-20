#  RequestKeyTrade
```POST https://api.stntrading.eu/RequestKeyTrade/v1```
- `apikey`
- `action`: This can be `buy` or `sell`
- `amount`: The amount of keys you want to buy or sell. Can be a value between 1 and 10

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