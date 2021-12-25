#  GetKeyStock
```GET https://api.stntrading.eu/GetKeyStock/v1?apikey={apikey}```

## Example Response
### Success

```
{
  "success": 1,
  "result": {
    "stock": {
      "canBuy": 15,
      "canSell": 15,
      "stockLevel": 1288,
      "stockLimit": 2000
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