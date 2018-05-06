# Functional Component Hierarchy

## Root
  * App
    * Header
    * Page (Route Switch- NewsFeed(index) '/', Profile(show) '/users/:id/, FriendList '/friends/:userId' or query?)
    * Footer

### Header
* NavBar (left to right)
  * Left
    * Logo (link to newsfeed)
    * Search Bar

  * Right
    * Avi and UserName with link to userprofile
    * Notifications
    * Friend Requests
    * LogOut Button

### Pages (to feature endless scroll)
  * Page: NewsFeed
    * Middle
      * NewPostForm(Wall Id == Self)
      * PostListIndexContainer (List of Posts in descending Chronological order, restricted by Own + Users on Friendslist)

    * Right
      * Trending News Feed (foreign api to find)

  * Page: Profile
    * Profile Header
      * Cover Photo
      * Profile Picture
      * Profile Nav (Friends, Photos, Update Info?)
    * Profile Left (persistent)
      * Mini Bio/Info
      * Friends Card (top 9?)
      * Photos Card (top 9?)
    * Profile Middle
      * PostIndexContainer(filtered by wallId, in descending chronological order, endless scroll)
    * Profile Right (when needed)
      * Update info form

  * Page: Friends
    *Friend cards (filtered by userId's friends or search query by name)

  * Page: Auth
    * Replace right nav bar with Login inputs
    * Sign Up
    * Sign In

### PostIndexContainer: Route(nested?) '/users/:userId/posts' (all posts userId is friends with)
  * PostListItem
    * Comments on Post

### CommentListContainer: Route '/posts/:postId/comments' or just user .include on query
  * CommentListItem
  * NewCommentForm