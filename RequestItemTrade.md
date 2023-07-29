#  RequestItemTrade
```POST https://api.stntrading.eu/RequestItemTrade/v1```
- `apikey`
- `fullRequest`: `${QUEUEREQUEST_JSON}`

### QueueRequest JSON Examples
#### QuickBuy
`{"request_type":"quick_buy","quick_buy":{"app_ctx_id":"440_2","full_name":"Name+Tag","amount":1}}`
#### Sell Items
`{"request_type":"sell_partially_qualified_item_instances","sell_partially_qualified_item_instances":{"app_ctx_id":"440_2","assets":[5473390021,5471275585,5236746864]}}`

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