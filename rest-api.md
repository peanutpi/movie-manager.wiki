| API                                                                             | Description                                                           |
|---------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| GET [/watchlists/{watchlistId}/movies](get-all-movies-for-watchlist)            | This API will retrieve all the movies for this watchlist.             |
| POST [/watchlists/{watchlistId}/movies/{imdbId}](add-movie-to-watchlist)        | This API will add a movie using it’s imdbId to the current watchlist. |
| GET [/movies?s={search text}](search-movie)                                     | This API will search movie based on the given texts.                  |
| DELETE [/watchlists/{watchlistId}/movies/{imdbid}](remove-movie-from-watchlist) | This API will remove a movie from given watchlist.                    |
| POST [/watchlists](create-watchlist)                                            | This API will create a new watchlist.                                 |
| DELETE [/watchlists/{watchlistId}](remove-watchlist)                            | This API will remove a watchlist.                                     |
| GET [/watchlists/](get-all-watchlist)                            | This API will retrieve all watchlists.                                     |
