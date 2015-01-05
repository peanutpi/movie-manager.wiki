| API                                              | Description                                                           |
|--------------------------------------------------|-----------------------------------------------------------------------|
| GET /watchlists/{watchlistId}/movies             | This API will retrieve all the movies for this watchlist.             |
| POST /watchlists/{watchlistId}/movies/{imdbId}   | This API will add a movie using it’s imdbId to the current watchlist. |
| GET /movies?s={search text}                      | This API will search movie based on the given texts.                  |
| DELETE /watchlists/{watchlistId}/movies/{imdbid} | This API will remove a movie from given watchlist.                    |
| POST /watchlists                                 | This API will create a new watchlist.                                 |
| DELETE /watchlists/{watchlistId}                 | This API will remove a watchlist.                                     |