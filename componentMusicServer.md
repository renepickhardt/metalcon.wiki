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
The server **can** store additional meta data for the music file passed as a JSON object. This meta data **must** be valid according to the MMDF specified below as the server will extract meta data and write it to all files created but the original one.
Besides this original version there will resamples. See [reading](#Read) part for more information.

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

## MMDF - Music Meta Data Format

MMDF is a format to specify which meta data has to be provided to store music items.  

A valid MMDF String is a valid JSON String having the following fields at least:
* artist
* title
* license

## Features

## Technologies (musicApplicationServer)
* we may have a look at [IceCast](http://www.icecast.org/) which is a music streaming server accessing source servers via own clients
* we may also use [locality-icecast](http://code.google.com/p/locality-icecast/) which is a ShoutCast streaming server in Java (GPL)
* if we need encryption and it is not available in one of the existing software products we may build an own streaming format, a [short example](http://www.csee.umbc.edu/~pmundur/courses/CMSC691C/Server.html) is available which does include encryption neither

## Responsible Developer
* Christian
* Sebastian
