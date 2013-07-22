#Software requirements - Fan view

## Low Entry Barrier:
Anyway Metalcon should be beginner-friendly, meaning when a new user enters the site, he already finds some information, can be defaults or data collected by Metalcon earlier. (e.g. via like button)

In addition a fan may be interested to keep the bands he subscribed to in other social networks before.
By connecting accounts of other services with Metalcon, it could be able to recreate the subscriptions to bands that also connected their profile of this specific service.

##Information retrieval
When a user comes to Metalcon, he wants to get relevant information about his social surroundings.
User may want to control the relenvance mechanism parameters used.

By **social surroundings** we mean:
* friends (friends of friends)
* records
* bands subscribed to
* venues (visited, matching music, friends visiting, local, bands)
* City (Region) of a User
* genre? (explicit / implicit)

By **Information** we mean distinguish formats and types of information:
**type of information**
+ new record of favourite bands are released
+ concert of favourite bands
+ concerts in own geographical location
+ which friends go to a concert
+ Reviews of records
+ ... **many more which all come done to entity of an entity in our metalcon social graph** (BFS 2).

**formats**
+ text
+ photos
+ music (embedded player)
+ videos (embedded player)
+ links
+ any semantic markup...



The interface should support the user by detecting the specific type of information given.

There is information automatically supplied by Metalcon, but the user can configure it to his likes.
+ a friend adds a person to his friend list (?)
+ a friend likes/subscribes to a band
+ a friend visits a venue
+ a band is going to play at a venue
+ a venue addes a band to their line up

### No Spam / only relevant information
For the user it is very important that he doesn't get too much information from entities and people he is not really interested in. 
Therefore we need a good measure of relevance.

## Music
The user may want to actively look for new music as well as getting recommendations based on his preferences.


## User self publication
The user should be able to express himself or can be able to provide information he wants to share with others.

Some users may like it to connect their metalcon profile to other services, e.g. last-fm scrobblers to show other users their recent played tracks or all-time favourites.

In addition to that, this data could be used to aggregate new recommendations.

## Bringing users together
Fans should be able to find other fans with similiar preferences, therefore an algorithm should include:
* played instruments
* music preferences
* venues he likes/visited
* home address
* age
* philosophie

## Search
User wants to be able to find other people, bands, venues. They may want to filter by different criteria such as age, gender, taste of music, address, aso.


## Shop
Users want to be able to purchase merchandise from favorite bands. Includes tickets, CDs, Shirts, MP3s, aso.