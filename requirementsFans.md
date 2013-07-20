#Software requirements - Fan view

##Information retrieval
When a user comes to MetalCon, he wants to get relevant informations about his social surroundings.
User may want to edit the relenvance mechanism parameters used.

Anyway MetalCon should be beginner-friendly, meaning when a new user enters the site, he already finds some information, can be defaults or data collected by MetalCon earlier. (e.g. via like button)

By social surroundings we mean:
* friends
* bands subscribed to
* venues (visited, matching music, friends visiting, local)

Information is a generic task. At least we discriminate between:
+ text
+ photos
+ music (embedded player)
+ videos (embedded player)
+ links

The interface should support the user by detecting the specific type of information given.

There is information automatically supplied by MetalCon, but the user can configure it to his likes.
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

In addition a fan may be interested to keep the bands he subscribed to in other social networks before.
By connecting accounts of other services with Metalcon, it could be able to recreate the subscriptions to bands that also connected their profile of this specific service.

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
