#  GetItemDetails
```GET https://api.stntrading.eu/GetItemDetails/v1?apikey={apikey}&full_name={fullname}```
- `full_name`: Item Name from [GetSchema](https://github.com/STNTrading/public-api/wiki/GetSchema)

## Example Response
### Success

```
{
  "success": 1,
  "item": {
    "full_name": "Strange Golden Frying Pan",
    "pricing": {
      "buy": {
        "keys": 2019,
        "metal": 62.88
      },
      "sell": {
        "keys": 3040,
        "metal": 0
      }
    },
    "stock": {
      "level": 0,
      "limit": 1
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