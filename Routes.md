# Routes

## Backend
## HTML
GET / StaticPagesController#root

## API Endpoints

### users
* POST /api/users - sign up
* PATCH /api/users/:userId - update name or avatar
* GET /api/users - get index of users for name and avi for friends index

### session
* POST /api/session - log in
* DELETE /api/session - log out

### profiles
* POST /api/profiles
* PATCH /api/profiles/:postId


### posts
* GET /api/posts - return all posts (filtered by user/wall id)
* POST /api/posts/:postId - create a post
* PATCH /api/posts/:postId - edit a post
* DELETE /api/posts/:postId - delete a post

### comments
* GET /api/posts/:postId/comments - return all comments on a post
* POST /api/comments/:commentId - create a comment
* PATCH /api/comments/:commentId - edit a comment
* DELETE /api/comments/:commentId - remove a comment

### friends (custom route)
* POST /api/users/:userId/friends/:friendId - send friend request or acceptance
* GET /api/users/:id/friends - return list of users friends
* GET /api/friends?query - return list of users meeting query criteria

## Frontend
* / - newsfeed
* /login - login landing
* /signup - sign up landing
* /users/:id - user profile page
* /friends/:userId - friends of userId
* /friends/search - friends by query
