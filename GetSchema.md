#  GetKeyPrices
```GET https://api.stntrading.eu/GetSchema/v1?apikey={apikey}```
- `type`: Optional Parameter for requesting only items of a certain category, such as `Currency`, `Items`, `Hats`, ...

## Example Response
### Success

```
{
  "success": 1,
  "result": {
    "schema": [
      "Mann Co. Supply Crate Key",
      "Non-Craftable Mann Co. Supply Crate Key",
      "Reclaimed Metal",
      "Refined Metal",
      "Scrap Metal"
    ]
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