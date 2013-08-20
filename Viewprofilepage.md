* Back to Overview? --> [[Views]]

## What should be accomplished on the profile page?
* profile's public view (displayed for non-registered user)
  * Header (user's nickname)
  * Profile picture
  * Friends list
  * Last 'shout to your crowd' update
  * Personal data ('about me' text,  job, interests, extern website link)
  * Favored bands
  * Bought Music albums
* Other's profile (inherits all aspects from 'profile's public view')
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
    * separate view page if play list >10 tracks (?)
  * User's last activities (e.g. using 'like button' anywhere on metalcon)
    * How much content will be displayed? (sub view for showing more activities?)
* Own profile (inherits all aspects from 'other's profile')
  * Changeability for adjustable profile data
  * Feature 'Who visited your profile page last?'
  * Creating a personal favorite play list (e.g. ~100 tracks)

## Interaction with news feed
* adding friends to list
* new 'shout to your crowd' entry
* updating personal data
* new favored band
* new bought album
* new photo gallery
* new activities in any discussions
* new favored venue
* attending an event
* user comment your entry in his shout box
* new/ changes in user's play list
* new activities (e.g. like button)

## which sub views exist

* profile's public view (displayed for non-registered user)
  * none
* Other's profile (inherits all aspects from 'profile's public view')
  * [[viewShowAvatar]]
  * [[viewShowFriends]]
  * [[viewShowGallery]]
  * [[viewShowDiscussion]]
  * ([[viewShowVenues]])
  * ([[viewShowEvents]])
  * [[viewNewShoutboxEntry]]
  * [[viewShowPlaylist]]
  * ([[viewShowActivities]])
* Own profile
  * [[viewEditAvatar]]
  * [[viewEditFriends]]
  * [[viewChangingProfileData]] (change general and personal data)
  * [[viewEditGallery]] (add, edit or delete galleries)
  * [[viewShowDiscussion]]
  * [[viewEditBands]] (add or delete favored bands)
  * [[viewEditAlbums]] (add or delete bought albums)
  * [[viewEditVenues]]
  * [[viewEditEvents]]
  * [[viewEditPlaylist]] (add, edit or delete the single list)
  * ([[viewShowActivities]])
  * [[viewNewShoutboxEntry]] (add a entry in your own shout box)
  * [[viewNewShoutboxComment]] (add a comment below other user's post in your own shout box)

## how will this be realized (which components do we need)?

## what will it look like?

## Future features:
* Visitor counter (available for the own profile page)