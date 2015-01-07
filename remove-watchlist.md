# Delete watchlist.

This API is used to delete a watchlist.

## Request
### Http Request
```
DELETE /watchlists/{watchlistId}
```

### Authorization

### Path parameters
| Parameter | Type   | Description |
| --------- | ------ | ------------|
| watchlistId | string | id of watchlist to be delete. |

### Query parameters
N/A

### Request Body
N/A
## Response

### Success
Response status: 204
### Error

```
{
  "message": "Error Message"
}
```

- `message` will be message from list below.

| Http Status code | Message |
| ---------------- | ----------- |
| 404| No watchlist found for this id. |