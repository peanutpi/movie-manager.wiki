# Add movie to watchlist.

This API is used to add movie to watchlist.

## Request
### Http Request
```
POST /watchlists/{watchlistId}/movies/{imdbId}	
```

### Authorization
N/A

### Path parameters
| Parameter | Type   | Description |
| --------- | ------ | ------------|
| watchlistId | string | id of watchlist. |
| imdbId | string | id of movie to add it to a watchlist. |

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
| 404 | No watchlist found for this id {} |
| 404 | No movie found for this id {} |
