# Get all movies for watchlist

This API is used to retrieve all movie for a watchlist. It includes,

- Movie title, year etc.

## Request
### Http Request
```
GET /watchlists/{watchlistId}/movies
```

### Authorization
N/A

### Path parameters
| Parameter | Type   | Description |
| --------- | ------ | ----------- |
| watchlistId | String | Id of watchlist for which we want all the movies. |

### Query parameters

### Request Body

## Response

### Success

```
[
  {
    "imdbId": "tt3742284",
    "title": "N.H 10",
    "year": "2015",
    "rated": "N/A",
    "released": "06 Jan 2006",
    "runtime": 94,
    "genre": [
      "Thriller"
    ],
    "director": "Navdeep Singh",
    "writer": [
      "Sudip Sharma"
    ],
    "actors": [
      "Neil Bhoopalam",
      "Darshan Gandas",
      "Ravi Jhankal",
      "Deepti Naval"
    ],
    "plot": "A woman, stacked against all odds, manages to not just stick it out but indeed give it back.",
    "language": [
      "Hindi"
    ],
    "country": "India",
    "awards": "N/A",
    "poster": "N/A",
    "metascore": 57,
    "imdbRating": 7.8,
    "imdbVotes": 120620,
    "type": "movie"
  },
  {
    "imdbId": "tt3742244",
    "title": "N.H 11",
    "year": "2015",
    "rated": "N/A",
    "released": "06 Jan 2006",
    "runtime": 94,
    "genre": [
      "Thriller"
    ],
    "director": "Navdeep Singh",
    "writer": [
      "Sudip Sharma"
    ],
    "actors": [
      "Neil Bhoopalam",
      "Darshan Gandas",
      "Ravi Jhankal",
      "Deepti Naval"
    ],
    "plot": "A woman, stacked against all odds, manages to not just stick it out but indeed give it back.",
    "language": [
      "Hindi"
    ],
    "country": "India",
    "awards": "N/A",
    "poster": "N/A",
    "metascore": 57,
    "imdbRating": 7.8,
    "imdbVotes": 120620,
    "type": "movie"
  },
  ...
]
```

### Error

```
{
  "message": "Error Message"
}
```

- `message` will be message from list below.

| Http Status code | Message |
| ---------------- | ----------- |
| 404 | No watchlist found for id {} |
