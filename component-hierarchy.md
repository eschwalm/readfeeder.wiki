# Functional Component Hierarchy

## Root
* App
  * HeaderBar
  * NavBar
  * MainPage
  * Footer

## HeaderBar
* Components:
    * SessionButtonsContainer + SessionButtons
* State: session

## SideNavBar
* DefaultNavButtons
* CollectionIndexButtons
* BoardIndexButtons

## MainPage

### Collections
 * Collections
    * Collection
       * CollectionIndexItem

### Feeds
* FeedIndexContainer + FeedIndex
* Route: /#/all
* State: feeds
* Components:
    * FeedIndexItem
        * State: feeds[:id], articles[:id], ui

* FeedShowContainer + FeedShow
* Route: /#/category/feed[:name]
* State: feeds[:id], articles[:id], ui

### Session
* SessionFormContainer + SessionForm
* Route: /#/login and /#/signup
* State: errors.login

### Boards
* BoardsContainer + BoardsIndexItem
* Route: /#/board/board[:id]
* State: articles[:id]

### ReadLater
* ReadLaterContainer
* Route: /#/saved
* State: articles[:id]
