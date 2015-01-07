# Create watchlist

This API is used to create new watchlist. This watchlist will have no movie included at the time of creation.

## Request
### Http Request
```
POST /watchlists
```

### Authorization
N/A

### Path parameters
N/A

### Query parameters
N/A

### Request Body
```
{
  "name": "sample watchlist"
}
```

## Response

### Success
- Response status : `201`
### Error

```
{
  "message": "Error Message"
}
```

- `message` will be message from list below.

| Http Status code | Message |
| ---------------- | ----------- |
| 409 | Watchlist with same name already there. |
| 400 | watchlist name is missing. |