# Enpoints
WIP

This documents serves as a reference to which endpoints are available, how to use them and what their parameters are.
Endpoints marked with (*) requires user to authorize first, otherwise the api would return unauthorized error.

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
#### `GET /search`
| Parameter | Required | Description |
| --------- | -------- | ----------- |
| `q` | Yes | Specifies the search term to search form |
| `limit` | No | Limits the number of entries in films, creators and users |

