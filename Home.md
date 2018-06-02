# Enpoints
WIP

This documents serves as a reference to which endpoints are available, how to use them and what their parameters are.  
Endpoints marked with (*) requires user to authorize first, otherwise the api would return unauthorized error.  
Every endpoint has table which specifies its parameters. Parameters starting with `:` are url parameters and others are query parameters.  
Also every information here can be innacurate before it is tested properly.  
Checked items are documented.

List of all endpoints:  
- [x] [`GET /indentity`](www.google.com)  
- [x] `GET /home`  
- [x] `GET /search/:type`  
- [ ] `GET /autocomplete/:type`  
- [ ] `GET /creator/:creator_id`  
- [ ] `GET /creator/:creator_id/films`  
- [ ] `GET /creator/:creator_id/videos`  
- [ ] `GET /creator/:creator_id/photos`  
- [ ] `GET /film/:film_id`  
- [ ] `GET /film/:film_id/photos`  
- [ ] `GET /film/:film_id/videos`  
- [ ] `GET /film/:film_id/comments`  
- [ ] `GET /film/:film_id/trivia`  
- [ ] `GET /film/:film_id/creators`  
- [ ] `GET /film/:film_id/my-ratings`  
- [ ] `GET /film/:film_id/my-comment`  
- [ ] `GET /film/:film_id/episodes`  
- [ ] `GET /cinema/nearest`  
- [ ] `GET /cinema/towns`  
- [ ] `GET /cinema/:cinema_id`  
- [ ] `GET /cinema/favorites`  
- [ ] `GET /charts/:chart_name`  
- [ ] `GET /user/:user_id`  
- [ ] `GET /user/:user_id/film-ratings`  
- [ ] `GET /user/:user_id/film-comments`  
- [ ] `GET /user/:user_id/:fanclub`  
- [ ] `GET /user/:some_id/favorites-add`  
- [ ] `GET /user/:some_id/favorites-remove`  
- [ ] `GET /watchlist`  
- [ ] `GET /tv/tips`  
- [ ] `GET /tv/schedule`  
- [ ] `GET /tv/stations`  
- [ ] `GET /tv/stations`  
- [ ] `GET /ad/banner`  
- [ ] `GET /ad/ad-mob`  
- [ ] `GET /ad/splash`  
- [ ] `GET /ad/bottom`  
- [ ] `GET /messages`  
- [ ] `GET /messages/thread`  
- [ ] `GET /messages/delete`  
- [ ] `GET /messages/delete`  
- [ ] `GET /messages/unread-threads`  
- [ ] `GET /messages/send`  
- [ ] `GET /messages/contacts`  
- [ ] `GET /video/types`  
- [ ] `GET /release/:release_type`  