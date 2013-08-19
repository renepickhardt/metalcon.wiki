## What should be accomplished on the profile page?

### profile's public view (displayed for non-registered user)
* Header (user's nickname)
* Profile picture
* Friends list
* Last 'shout to your crowd' update
* Personal data ('about me' text,  job, interests, extern website link)
* Favored bands
* Bought Music albums

### Other's profile (inherits all aspects from 'profile's public view')
* Similarities with your own profile data (friends, bands, albums, locations, events)
  * No separate view Page, should be displayed like auto-complete suggestions)
* General data (real name, registration date, gender, birthday, region)
* Photo gallery
* Discussions, the user started or participates
* Favored venues
  * Display all venues or maximized number of venues? (sub view for showing all venues?)
* Appealed events
  * Display all events or maximized number of events? (sub view for showing all events?)
* Shout box 
* user's favorite play list (e.g. ~100 tracks)
* User's last activities (e.g. using 'like button' anywhere on metalcon)
  * How much content will be displayed? (sub view for showing more activities?)

### Own profile (inherits all aspects from 'other's profile')
* Changeability for adjustable profile data
* Feature 'Who visited your profile page last?'
* Creating a personal favorite play list (e.g. ~100 tracks)

## Interaction with news feed
* 

## which sub views exist

### profile's public view (displayed for non-registered user)
* none

### Other's profile (inherits all aspects from 'profile's public view')
* viewShowSimilarities
* viewShowGallery
* viewShowFriends
* viewShowDiscussion
* (viewShowVenues)
* (viewShowEvents)
* viewNewShoutboxEntry
* viewShowPlaylist
* (viewShowActivities)

### Own profile (inherits all aspects from 'other's profile')
* viewChangingAvatar
* viewChangingProfileData (opportunity to change general and personal data)
* viewCreateGallery
* viewEditBands (opportunity to add or delete favored bands)
* viewEditAlbums (opportunity to add or delete bought albums)
* viewCreatePlaylist

## how will this be realized (which components do we need)?

## what will it look like?

## Future features:
* Visitor counter (available on own profile page)