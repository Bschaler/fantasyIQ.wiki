## Teams Routes 

* GET /api/teams - get user's teams
* POST /api/teams - create new team
* GET /api/teams/:id - get one team (make sure they own it)
* PUT /api/teams/:id - update team info
* DELETE /api/teams/:id - delete team

## Team Roster Routes (NEW)
* GET /api/teams/:id/players - Get team's roster
* POST /api/teams/:id/players - Add player to team roster
* DELETE /api/teams/:id/players/:playerId - Remove player from roster

## Player Notes Routes (watchlist)

* GET /api/player-notes - get all user's player notes
* POST /api/player-notes - add player to watchlist
* GET /api/player-notes/:id - get specific note (do I need this?)
* PUT /api/player-notes/:id - edit player note
* DELETE /api/player-notes/:id - remove from watchlist

## Trade Scenarios Routes

* GET /api/trade-scenarios - get user's saved trade ideas
* POST /api/trade-scenarios - create new trade scenario
* GET /api/trade-scenarios/:id - get one trade scenario
* PUT /api/trade-scenarios/:id - update trade (change players, notes etc)
* DELETE /api/trade-scenarios/:id - delete trade idea

## Blog Posts Routes 

* GET /api/blog-posts - get all posts from everyone
* POST /api/blog-posts - create new post
* GET /api/blog-posts/:id - get one post
* PUT /api/blog-posts/:id - edit post (only if you own it)
* DELETE /api/blog-posts/:id - delete post (only if you own it)

### Notes:

* All routes except auth need user to be logged in
* Users can only edit/delete their own stuff
* Need to add error handling
* Should probably add some filtering later 