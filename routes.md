# Routes

## API Endpoints

### Users
* POST /api/users - sign up

### Session
* POST /api/session - sign in
* DELETE /api/session - sign out

### Feeds
* GET /api/feeds - returns subscribed feeds by user
* GET /api/feeds/:id - returns articles for a single feed by :id
* POST /api/feeds - subscribes user to a RSS feed

### Collections
* GET /api/collections - all collections by user
* POST /api/collections - creates a new collection
* GET /api/collections/:id - returns all feeds associated with collection
* POST /api/collections/:id - creates an association between a feed and collection
* DELETE /api/collections/:id - deletes a collection
* DELETE /api/collections/:id/feed/:feedId - deletes the association between a feed and collection

### Articles
* GET /api/articles/:id - returns an article by id
* GET /api/articles/saved - returns articles that have been saved to read later


### Boards (bonus)
* GET /api/boards - return all boards created by user
* POST /api/boards - creates a new board
* GET /api/boards/:id - returns all articles associated with a board
* DELETE /api/boards/:id - deletes a board
* POST /api/boards/article/:articleId - adds an article to a board
* DELETE /api/boards/article/:articleId - removes association between article and board

## Frontend Routes

* / - Homepage
* /login
* /signup
* /all - all feeds
* /collections - collection list
* /collections/:name - feeds by collection
* /feeds - feeds list
* /feeds/:id - feeds list item
* /feeds/:id/articles - articles by feed
* /feeds/:id/articles/:id - article item
* /saved - articles saved to read later
* /add - add content page 
* /discover - discover new feeds page
