# Functional Component Hierarchy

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
      * Profile Nav (Friends, Photos, Bio?)
    * Profile Left (persistent)
      * Mini Bio
      * Friends Card (top 9?)
      * Photos Card (top 9?)
    * Profile Middle
      * PostIndexContainer(filtered by wallId, in descending chronological order, endless scroll)

  * Page: Friends
    *Friend cards (filtered by userId's friends or search query by name)

  * Page: Auth
    * Sign Up
    * Sign In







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