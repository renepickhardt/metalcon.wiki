* Back to Overview? --> [[Views]]
* Anything missing? Please feel free to add anything you want!

## What should be accomplished here?
* header
  * Metalcon logo
  * search blank
     * searching button --> [[viewSearchResult]]
* band logo 
  * top: logo.gif --> no default font
  * below: 
     * 1st row: album name
     * 2nd row: album type, band name, year
     * e.g.: KILL 'EM ALL | studio album by Metallica (1983)
* album data
  * album photo
     * Changing album photo
  * band name, album type/ -name, label, year of the release
  * change data
     * request for changing any data which will be validated by an admin
     * track list, release date, label
* button "I have this album"
  * adding this record to user's bought albums' list
* like button
  * add this album to user's list of albums, the user likes
  * display number of like button clicks
  * shows around max. 6-8 friends if they've this album
  * hyper-link "Show all friends" if more than 6-8 friends have this album
  * "unlike" button, if already liked this album
     * remove this album from user's list of albums, the user likes
* sharing this record page
  * open a new [[viewShareAlbum]] with automatically copied album-link in a text panel
  * sending a message to a friend (metalcon intern)
  * user name, typed in as message's receiver, doesn't exist?
     * error message to user "Your friend doesn't exist! Try again!"
     * new try for typing receiver's name with emptied blanks
* track list
  * add a track list or edit an existing track list --> [[viewEditAlbum]]
* rate this album (1 to 5 stars)
* hyper-links
  * show written reviews (if already existing) or --> [[viewAllReviews]]
  * "Write an own review about this album!" --> [[viewNewReview]]
* show another albums from the same band
  * list with all released studio albums, live albums, EPs, LPs, Slits, Singles
* report this record to an metalcon admin
  * in case that there's wrong or forbidden content
* discussions about this album (news feed)
  * starting new discussions
  * commenting existing discussions
  * show all discussions (if whole list isn't displayed)
  * report a discussion (in case of forbidden content)

## Interaction with news feed 
* new interaction in attending discussions
* user (un)likes an album

## Which sub views exist
* [[viewFriendFans]]
* [[viewShareAlbum]]
* [[viewEditAlbum]] (Changing album data)
* [[viewReportAlbum]]
* [[viewAllDiscussions]] (if there are too many discussions to display them directly)
* [[viewTracklist]]
* [[viewAllReviews]]
* [[viewNewReview]]

## How will this be realized (which components do we need)?

## What will it look like?

## Future features
* Audio player
  * 1-3 songs for listening, chosen and uploaded by the band members/ -admin
* Video player (youtube)
  * 1-2 videos for watching, chosen and linked by the band members/ -admin
* Opportunity of buying this album on amazon or somewhere else