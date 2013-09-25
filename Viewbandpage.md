* Back to Overview? --> [[Views]]

## What should be accomplished here?
* _every user:_ watch and change band data: add (if not exist yet), edit or delete)
  * band's logo (jpg/ png file) 
     * uploading a new band logo
  * band's name (stadard font)
  * music genre
  * city of foundation
  * external homepage link
  * band photo (don't be confused with band's logo!)
     * uploading a new band photo
  * band biography text field
  * band members' list
     * table with 2 columns: name, instrument(s)
     * band admin named at last 'member' in the list
* like button
  * adding this band to user's favored bands' list
  * if already liked this band: dislike button for removing this band 
* 'fan' counter
  * number of like button clicks
  * shows < 5 friends if they're also fans from this band
  * if less than 8 friends available, show random remaining users
  * show all friend-fans if more than 6-8 --> [[viewAllFriendFans]]
  * released records
     * list with all studio albums, live albums, EPs, LPs, Slits, Singles
     * link: "watch all" records (if > 4 releases) --> [[viewAllRecords]]
     * "Any record missing?" --> [[viewNewRecord]]
* report this band to a metalcon admin
* <5 similar bands (same genre)
* photo galleries
  * photos can be published by all users
* band's future events (show < 5)
  * if more than 4 events: "show all" --> [[viewAllEvents]]
  * "Any event missing?" --> [[viewNewEvent]]
* discussions about this band
   * starting new discussions
   * commenting existing discussions
   * show all discussions (if whole list isn't displayed)
* _band admin:_ "Shout to your crowd"-entry as this band

## Interaction with news feed 
* New... 
   * Band photo
   * Band logo
   * 'Shout to your crowd' entry
* Changes in...
   * Album collection
   * Photo galleries
   * Events
   * Members list
* New Interaction in attending discussions

## Which sub views exist
### bandInfoTab
Band name,
city,
members,
date of foundation,
genres,
profile pictures,
description

### [Events](viewEventsTab)
Events the band performs at sorted by distance (social and geographical) and musical similarity

### [Records](viewRecordsTab)
All records released by the band, sorted by release date (desc.) 

### [Users](viewUsersTab)
All user who like the band, sorted by social distance

### [Photos](viewPhotosTab)
Photos uploaded by the band or tagged with the band, sorted by date and popularity limited to a certain number of photos per owner

### [Tracks](viewTracksTab)
view all tracks tagged with the band or uploaded by the band, sorted by release date and grouped by records (if possible)

### [Recommendations](viewRecommendationsTab)
similar bands,
venues where this or similar bands perform

### Newsfeed
shoutToYourCrowd

**OQ: should shout be aquired from records and tracks?**

## How will this be realized (which components do we need)?

## What will it look like?

## Future features:
* Audio player
   * 4-6 songs for listening, chosen and uploaded by the band members/ admin
* Video player (youtube)
   * 4-6 videos for watching, chosen and uploaded by the band members/ admin