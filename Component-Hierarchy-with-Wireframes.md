Functional Component Hierarchy

## Root
  * App
    * Header
    * Page (Route Switch- NewsFeed, Profile, FriendList)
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

Pages (to feature endless scroll)
  * Page: NewsFeed
    * Middle
      * NewPostForm(Wall Id == Self)
      * PostListIndexContainer (List of Posts in descending Chronological order, restricted by Own + Users on Friendslist)

    * Right
      * Trending News Feed (foreign api to find)







## Main Page
* TopNavBar
* * Left
* * Right

* MainPage
* Chat
*FriendsOnline

## ProfileContainer
*  ProfileHeadContainer
* * CoverPhoto
* * ProfilePic
* * ProfileNavBar

* CreatePostForm
* Post
* IntroCard
* PhotosCard
* FriendsCard

## Friending

## Comments/Posts

## News Feed

## Account Creation/Login