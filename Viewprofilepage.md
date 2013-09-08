* Back to Overview? --> [[Views]]
* Anything missing? Please feel free to add anything you want!

## Questions
* How will the feature "shout to your crowd" looks like?
  * Will this feature replace the status messages?
* Will there still exist a shout box at a profile's bottom?
* proposal for personal data: hair length?

## What should be accomplished on the profile page?
* most profile data visibility options will be set by profile's owner
  * user choose, what will be seen by friends, public users or just nobody
  * [[viewSettingsPrivacy]] (sub view from [[viewSettings]])
* "change data" button will only be available at user's own profile page!
* "cange visibility" button will only be available at user's own profile page!
* what should be accomplished:
  * **user name**
  * **similarities** to your own profile data (friends, bands, albums, locations, events)
     * profile will show just numbers of each similarites
     * click "Show it to me!" to watch in detail --> [[viewSimilarities]]
  * **status** message/ shout to your crowd ?
     * _own profile:_ creating a new post
  * **profile picture**/ photo
     * _own profile:_ change profile picture button --> [[viewSettingsProfile]]
     * _foreign profile:_
         * click picture for closeup --> [[viewShowAvatar]]
         * below picture: messaging button --> [[viewPersonalMailbox]]
         * moshing button
         * becoming friends button (if already friends: cancel friendship button)
              * ask user, whether he's sure to add this user to his friedns
              * "validate" button, "cancel" button
  * **friends list**
     * show just 6 friends (prefered common friends)
     * to see all friends, user must be a friend
     * _foreign profile:_ button to watch all friends --> [[viewAllFriends]]
     * _own profile:_ "edit" button to watch own friends/ to edit list --> [[viewSettingsFriends]]
  * **general data**
     * _own profile:_ "edit" button --> [[viewSettingsProfile]]
     * real name
     * registration date
     * gender, birthday
     * region
  * **personal data**
     * _own profile:_ "edit" button --> [[viewSettingsProfile]]
     * 'about me' text
     * job
     * hobbies
     * movies
     * interests
     * extern website link
  * **favored bands**
     * _own profile:_ "edit" button --> [[viewSettingsProfile]]
     * show <= 20 favored bands, chosen by profile's owner
     * user can choose, how it will be ordered, what (how many) bands will be shown at profile
     * if no bands chosen: "This user didn't set any favorite bands yet."
  * **bought music albums**
     * _own profile:_ "edit" button --> [[viewSettingsProfile]]
     * show <= 20 bought albums, chosen by profile's owner
     * user can choose, how it will be ordered, what (how many) albums will be shown at profile
     * if no albums available: "This user didn't bought any albums yet."
  * **photo galleries**
     * show <= 4 albums
     * _foreign profile:_ 
         * button to watch all galleries --> [[viewAllGalleries]]
         * click on a displayed album to watch all photos from this gallery --> [[viewShowGallery]]
     * _own profile:_ "edit" button to watch/ edit all galleries --> [[viewSettingsGalleries]]
     * if no galleries available: "This user didn't create any galleries yet."
  * **discussions**, the user started or participates ([[viewNewsFeed]])
  * **favored venues**
     * show <= 5 venues
     * _foreign profile:_ button to watch all venues --> [[viewUserVenues]]
     * _own profile:_ button to watch/ edit selected venues --> [[viewSettingsProfile]]
  * **appealed events**
     * show <= 5 events
     * _foreign profile:_ button to watch all events --> [[viewUserEvents]]
     * _own profile:_ button to watch/ edit own events --> [[viewMyCalender]]
  * **shout box** (replaced by news feed?)
  * **favorite playlist**
     * max. 100 tracks
     * _foreign profile:_ 
         * button to watch whole playlist (if > 10 tracks) --> [[viewPlaylist]]
         * if no playlist exist: "This user didn't create a favorite playlist."
     * _own profile:_ 
         * button to watch/ edit playlist --> [[viewSettingsProfile]]
         * if no playlist exist: "edit" button to create a playlist --> [[viewSettingsProfile]]
  * last **profile visitors**
     * shows last 6 visitors (thumbnail + user's name)
     * thumbnail and name, both links to visitor's profile page

## Interaction with news feed
* Adding friends to list
* New 'shout to your crowd' entry
* Updating personal data
* New favored band
* New bought album
* New photo gallery
* New activities in any discussions
* New favored venue
* Attending an event
* User comment your entry in his shout box
* New/ changes in user's play list
* New activities (e.g. like button)

## Which sub views exist
* [[viewShowSimilarities]]
* [[viewSettingsProfile]]
* [[viewShowAvatar]]
* [[viewPersonalMailbox]]
* [[viewAllFriends]]
* [[viewShowGallery]] (shows a special album and including photos)
* [[viewAllGalleries]] (shows all galleries from a user)
* [[viewUserVenues]]
* [[viewUserEvents]]
* [[viewMyCalender]]
* [[viewPlaylist]]
* [[viewSettingsPrivacy]]
* [[viewSettingsFriends]]
* [[viewSettingsGalleries]] (shows all galleries from user and 5 newest galleries from friends)
* ([[viewShowDiscussion]])
* ([[viewNewShoutboxEntry]]) (add an entry in your own or foreign shout box)
* ([[viewNewShoutboxComment]]) (add a comment below other user's post in your own shout box)

## How will this be realized (which components do we need)?

## What will it look like?

## Future features:
* Visitor counter (available for the own profile page)