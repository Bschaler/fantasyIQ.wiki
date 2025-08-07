Redux State Shape


Basic State Structure

javascript{
  user: {
    currentUser: { id: 1, username: "john123", email: "john@email.com" },
    isLoggedIn: true,
    loading: false
  },
  
  teams: {
    userTeams: [],
    loading: false
  },
  
  roster: {
    players: [],
    loading: false
  },
  
  watchlist: {
    playerNotes: [],
    loading: false  
  },
  
  trades: {
    scenarios: [],
    loading: false
  },
  
  community: {
    posts: [],
    loading: false
  }
}

What Each Thing Does
* user - login stuff, who's currently using the app
* teams - array of the user's fantasy teams with basic info
* roster - roster of players on whatever team they're currently looking at
* watchlist - all the player notes they saved
* trades - saved trade ideas, functionality for this will be basic for MVP, would love to expand on this down there road
* community - blog posts from everyone who has an account


Actions I Need
Basic CRUD:

* GET_TEAMS, ADD_TEAM, UPDATE_TEAM, DELETE_TEAM // user's teams
* GET_ROSTER, ADD_PLAYER, REMOVE_PLAYER // user's team's roster
* GET_NOTES, ADD_NOTE, UPDATE_NOTE, DELETE_NOTE // player notes
* GET_TRADES, ADD_TRADE, UPDATE_TRADE, DELETE_TRADE // trade scenario
* GET_POSTS, ADD_POST, UPDATE_POST, DELETE_POST // blog


* Keeping it simple with basic arrays and objects
* Each section gets loading state for API calls



File Setup
store/
*   index.js - main store setup
*   user.js - auth stuff
*   teams.js - teams
*   watchlist.js - player notes
*   trades.js - trade scenarios  
*   community.js - blog posts
