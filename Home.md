# Enpoints
WIP

This documents serves as a reference to which endpoints are available, how to use them and what their parameters are.  
Endpoints marked with (*) requires user to authorize first, otherwise the api would return unauthorized error.  
Every endpoint has table which specifies its parameters. Parameters starting with `:` are url parameters and others are query parameters.  
Also every information here can be innacurate before it is tested properly.

## Get user identity (*)  
Get logged in user identity, which contains user info, avatar and some additional info.  
#### `GET /indentity`
##### Query parameters
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

## List home data
Lists data that is display on home screen of application, this includes selection of movies, trailers, tv tips and cinema releases.
#### `GET /home`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `data` | No | Can be one of or multiple of: ```new_videos, tv_tips, cinema_releases, dvd_releases, bluray_releases, film_profile_visits, creator_profile_visits, adverts``` separated by `,` without spaces. Specifies what we want api to return in response. |
| `limit` | No | Limits `data` entries, but does not apply to `creator_profile_visits` and `new_videos` |
| `creator_profile_visits_limit` | No | Limits `creator_profile_visits` entries. |

## Search films, creators and users
Searches for films, creators and users with given query.
#### `GET /search/:type`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `:type` | No | Specifies which type to search for, if not specified, it searches for all of them. Can be one of `films`, `creators`, `users`|
| `q` | Yes | Specifies the search term to search form |
| `limit` | No | Limits the number of entries in films, creators and users |

## Search autocomplete
Search for films, creators and users and returns autocomplete entries.
#### `GET /autocomplete/:type`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `:type` | Yes | Can be one of `films`, `creators`, `users`. Specifies which type to query autocomplete for. |
| `q` | Yes | The query to search for. |

## Creator
#### `GET /creator/:creator_id`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

## Films from creator
#### `GET /creator/:creator_id/films`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| return | ? | ? |

## Videos from creator
#### `GET /creator/:creator_id/videos`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Photos from creator
#### `GET /creator/:creator_id/photos`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Film
#### `GET /film/:film_id`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Photos from film
#### `GET /film/:film_id/photos`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Videos from film
#### `GET /film/:film_id/videos`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Comments from film
#### `GET /film/:film_id/comments`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Trivia from film
#### `GET /film/:film_id/trivia`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Creators from film
#### `GET /film/:film_id/creators`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## My rating for film (*)
#### `GET /film/:film_id/my-ratings`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## My comment for film (*)
#### `GET /film/:film_id/my-comment`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| offset | ? | ? |
| limit | ? | ? |

## Nearest cinemas
#### `GET /cinema/nearest`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| latitude | ? | ? |
| longitude | ? | ? |
| film_id | No | ? |
| only_with_schedule | No | ? |
| time_range | No | ? |

## Cinemas in town
#### `GET /cinema/towns`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| name | ? | ? |
| with_cinemas | ? | ? |
| film_id | ? | ? |
| only_with_schedule | ? | ? |
| time_range | ? | ? |

## Get cinema
#### `GET /cinema/:cinema_id`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

## Charts
#### `GET /charts/:chart_name`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| :chart_name | No | ? |
| offset | No | ? |
| limit | No | ? |

## User
#### `GET /user/:user_id`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| :user_id | Yes | ? |

## User film ratings
#### `GET /user/:user_id/film-ratings`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| :user_id | Yes | ? |
| offset | ? | ? |
| limit | ? | ? |

## User film comments
#### `GET /user/:user_id/film-comments`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| :user_id | Yes | ? |
| offset | ? | ? |
| limit | ? | ? |

## User sections
This endpoint is probably for querying favorites movies, shows, actors, etc.
#### `GET /user/:user_id/:fanclub`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| :user_id | Yes | ? |
| :fanclub | yes | ? |

fanclub can be: fanclub_films, fanclub_series, fanclub_shows, fanclub_actors, fanclub_actresses, fanclub_directors, fanclub_composers, fanclub_screenwriters, fanclub_cinematographers, favorites

## Favorites activity
#### `GET /favorites/activity`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| types | ? | Can be one of or both: film_rating,film_comment |
| limit | ? | ? |
| offset | ? | ? |

## Watchlist
#### `GET /watchlist`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| limit | No | ? |
| offset | No | ? |

## Watchlist with film id
Probably used to PUT film to watchlist, leaving as `GET for now...`
#### `GET /watchlist`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| film_id | ? | ? |

## Tv tips
#### `GET /tv/tips`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| limit | ? | ? |
| offset | ? | ? |
| date | ? | ? |
| orderBy | ? | ? |

## Tv schedule
#### `GET /tv/schedule`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| limit | ? | ? |
| offset | ? | ? |
| date | ? | ? |
| stations | No | ? |

## Tv stations
#### `GET /tv/stations`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

## Ad banner
#### `GET /ad/banner`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| width | ? | ? |
| height | ? | ? |
| section | ? | ? |
| parameters | No | key-value parameters |

## Releases
#### `GET /release/:release_type`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| date | ? | date in yyyy-MM-dd format |

:release_type is probably dvd or bluray (need to find out correct strings)

## Cinema favorites
#### `GET /cinema/favorites`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| film_id | No | ? |
| only_with_schedule | No | ? |
| time_range | No | ? |
| cinema_id | No | ? |

## Video types
#### `GET /video/types`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| type | No | ? |
| offset | ? | ? |
| limit | ? | ? |

## Admob ad
#### `GET /ad/ad-mob`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

## Splash ad
#### `GET /ad/splash`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| width | ? | ? |
| height | ? | ? |

## Bottom ad
#### `GET /ad/bottom`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| width | ? | ? |
| height | ? | ? |
| section | ? | ? |
| parameters | No | key-value parameters |

## Messages
#### `GET /messages`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| limit | ? | ? |
| offset | ? | ? |

## Thread messages
#### `GET /messages/thread`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| user_id | ? | ? |
| limit | ? | ? |
| offset | ? | ? |

## Delete messages from user
#### `GET /messages/delete`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| user_id | ? Probably | comma separated list without spaces |

## Delete messages by id
#### `GET /messages/delete`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| message_id | ? Probably | comma separated list without spaces |

## Unread threads
#### `GET /messages/unread-threads`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

## Favorites add
#### `GET /user/:some_id/favorites-add`
is :some_id user id or some other id like film or creator?

## Favorites remote
#### `GET /user/:some_id/favorites-add`
is :some_id user id or some other id like film or creator?

## Film episodes
#### `GET /film/:film_id/episodes`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| :film_id | Yes | ? |

## Messages send
#### `GET /messages/send`
This is probably sent messages.

| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

## Messages contacts
#### `GET /messages/contacts`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| No parameters | | |

