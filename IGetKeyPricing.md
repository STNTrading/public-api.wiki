#  IGetKeyPricing
```GET https://api.stntrading.eu/IGetKeyPricing/v1?apikey={apikey}```

## Example Response
### Success

```
{
  "success": 1,
  "result": {
    "pricing": {
      "buyPrice": 494,
      "sellPrice": 499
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