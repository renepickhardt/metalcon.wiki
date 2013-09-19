The music server is able to store and handle music files and distribute them to fans, websites and various services if they possess the right to do so.

The music server is split into two servers:  
1. music storage server: this server will store the music files and provide access to the files and the meta data. its purpose is to store all data and check if the files uploaded are valid music files. it will run as embedded service.  
2. music application server: this server will allow streaming of music files and the aggregation to records. it **may** include the right management for music data.


## Requirements
* Band: self promotion
* Band: Music Hosting
* Band: release Management
* Other Websites: receive content
* Fan: Wants to listen to new music


## API specification (musicStorageServer)

### Create

You can create single music files only.  
You have to pass an unique identifier for the piece of music you want to create.  
The server **can** store additional meta data for the music file passed as a JSON object. This meta data may contain any number of fields allowed in [VorbisComments](http://www.xiph.org/vorbis/doc/v-comment.html) and will be written to all files created but the original one. 
Besides this original version there will resamples. See [reading](#read) part for more information.

### Read

You can access a music file and its meta data by passing its identifier and specifying the version you want to retrieve. See the list for the versions existing below.  
You can also read the meta data stored for a music item exclusively.

#### Music Item Versions
* Original: retrieve the original file uploaded
* Basis: retrieve the basis audio file having the best quality besides the original file
* Stream: retrieve the audio file for streaming purpose having a low(er) bit rate

### Update

You can not update the music file but you can update the meta data by passing a JSON object.

### Delete

You can delete a music file by passing its identifier.


## Features

## Technologies (musicApplicationServer)
* we may have a look at [IceCast](http://www.icecast.org/) which is a music streaming server accessing source servers via own clients
* we may also use [locality-icecast](http://code.google.com/p/locality-icecast/) which is a ShoutCast streaming server in Java (GPL)
* if we need encryption and it is not available in one of the existing software products we may build an own streaming format, a [short example](http://www.csee.umbc.edu/~pmundur/courses/CMSC691C/Server.html) is available which does include encryption neither

## sites with CC music and APIs
''' for all examples: don't use this api key in large scale or our IP adress will be blocked '''
* http://developer.jamendo.com/v3.0/artists
** example http://api.jamendo.com/v3.0/tracks/?client_id=b6747d04&format=jsonpretty&limit=99&fuzzytags=heavy+metal&include=licenses+musicinfo+stats&groupby=artist_id
* http://freemusicarchive.org/api
** http://freemusicarchive.org/api/get/tracks.xml?api_key=60BLHNQCAOUFPIBZ&genre_id=31
* soundcloud (they also have the possibility to query against the correct license)
** http://developers.soundcloud.com/docs/api/reference#tracks
* http://www.artistserver.com/DeathMetal works fine but has a rather ugly user interface... should be possible to automatically compute / process and crawl
* bandcamp (they support cc music but i did not find out how to query their api against CC music)
** http://bandcamp.com/developer#Track_info
* http://opsound.org/genre/metal/ (no API but we can by hand or (better script) crawl the few songs)
* they don't allow bots http://www.tribeofnoise.com/faq.php#professional-q4 but it will be possible to include their music
* I am not sure if http://archive.org/search.php?query=metal%20AND%20mediatype%3Aaudio is of help

## Responsible Developer
* Christian
* Sebastian