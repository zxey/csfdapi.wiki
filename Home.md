# THIS IS OUTDATED, GO [HERE](https://github.com/zxey/csfdapi-spec) FOR CSFDAPI SPECIFICATION
I left this here for reference, all endpoints are being documented in csfdapi-spec repo as OpenAPI spec

# Enpoints
WIP

This documents serves as a reference to which endpoints are available, how to use them and what their parameters are.  
Endpoints marked with (*) requires user to authorize first, otherwise the api would return unauthorized error.  
Every endpoint has table which specifies its parameters. Parameters starting with `:` are url parameters and others are query parameters.  
Also every information here can be innacurate before it is tested properly.  
Checked items are documented and/or implemented.

List of all endpoints:  
- [x] [`GET /indentity`](01.-identity#get-identity)  
- [x] [`GET /home`](02.-home#get-home)  
- [x] [`GET /search/:type`](03.-search,-autocomplete#get-searchtype)  
- [ ] [`GET /autocomplete/:type`](03.-search,-autocomplete#get-autocompletetype)  
- [x] [`GET /creator/:creator_id`](04.-creator#get-creatorcreator_id)  
- [x] [`GET /creator/:creator_id/films`](04.-creator#get-creatorcreator_idfilms)  
- [x] [`GET /creator/:creator_id/videos`](04.-creator#get-creatorcreator_idvideos)  
- [x] [`GET /creator/:creator_id/photos`](04.-creator#get-creatorcreator_idphotos)  
- [ ] [`GET /film/:film_id`](05.-film#get-filmfilm_id)  
- [ ] [`GET /film/:film_id/photos`](05.-film#get-filmfilm_idphotos)  
- [ ] [`GET /film/:film_id/videos`](05.-film#get-filmfilm_idvideos)  
- [ ] [`GET /film/:film_id/comments`](05.-film#get-filmfilm_idcomments)  
- [ ] [`GET /film/:film_id/trivia`](05.-film#get-filmfilm_idtrivia)  
- [ ] [`GET /film/:film_id/creators`](05.-film#get-filmfilm_idcreators)  
- [ ] [`GET /film/:film_id/my-ratings`](05.-film#get-filmfilm_idmy-ratings)  
- [ ] [`GET /film/:film_id/my-comment`](05.-film#get-filmfilm_idmy-comment)  
- [ ] [`GET /film/:film_id/episodes`](05.-film#get-filmfilm_idepisodes)  
- [ ] [`GET /cinema/nearest`](06.-cinema#get-cinemanearest)  
- [ ] [`GET /cinema/towns`](06.-cinema#get-cinematowns)  
- [ ] [`GET /cinema/:cinema_id`](06.-cinema#get-cinemacinema_id)  
- [ ] [`GET /cinema/favorites`](06.-cinema#get-cinemafavorites)  
- [ ] [`GET /charts/:chart_name`](07.-charts#get-chartschartname)  
- [ ] [`GET /user/:user_id`](08.-user#get-useruser_id)  
- [ ] [`GET /user/:user_id/film-ratings`](08.-user#get-useruser_idfilm-ratings)  
- [ ] [`GET /user/:user_id/film-comments`](08.-user#get-useruser_idfilm-comments)  
- [ ] [`GET /user/:user_id/:fanclub`](08.-user#get-useruser_idfanclub)  
- [ ] [`GET /user/:some_id/favorites-add`](08.-user#get-usersome_idfavorites-add)  
- [ ] [`GET /user/:some_id/favorites-remove`](08.-user#get-usersome_idfavorites-remove)  
- [ ] [`GET /watchlist`](09.-watchlist#get-watchlist)  
- [ ] [`GET /favorites/activity`](09.-favorites#get-favoritesactivity)  
- [ ] [`GET /tv/tips`](11.-tv#get-tvtips)  
- [ ] [`GET /tv/schedule`](11.-tv#get-tvschedule)  
- [ ] [`GET /tv/stations`](11.-tv#get-tvstations)  
- [ ] [`GET /ad/banner`](12.-ad#get-adbanner)  
- [ ] [`GET /ad/ad-mob`](12.-ad#get-adad-mob)  
- [ ] [`GET /ad/splash`](12.-ad#get-adsplash)  
- [ ] [`GET /ad/bottom`](12.-ad#get-adbottom)  
- [ ] [`GET /messages`](13.-messages#get-messages)  
- [ ] [`GET /messages/thread`](13.-messages#get-messagesthread)  
- [ ] [`GET /messages/delete`](13.-messages#get-messagesdelete)  
- [ ] [`GET /messages/unread-threads`](13.-messages#get-messagesunread-threads)  
- [ ] [`GET /messages/send`](13.-messages#get-messagessend)  
- [ ] [`GET /messages/contacts`](13.-messages#get-messagescontacts)  
- [ ] [`GET /video/types`](14.-video#get-videotypes)  
- [ ] [`GET /release/:release_type`](15.-release#getreleaserelease_type)  