The music server is able to store and handle music files and distribute them to fans, websites and various services if they possess the right to do so.

## Requirements
* Band: self promotion
* Band: Music Hosting
* Band: release Management
* Other Websites: receive content
* Fan: Wants to listen to new music

## API specification

### Create

You can create single music files only.  
You have to pass an unique identifier for the piece of music you want to create.  
The server **can** store additional meta data for the music file passed as a JSON object.

### Read

You can access the stream of a music file by passing its identifier.  
You can also read the meta data stored for any number of music files by passing a list of identifiers.

### Update

You can not update the music file but you can update the meta data by passing a JSON object.

### Delete

You can delete a music file by passing its identifier.

## Features

## Technologies
* we may have a look at [IceCast](http://www.icecast.org/) which is a music streaming server accessing source servers via own clients
* we may also use [locality-icecast](http://code.google.com/p/locality-icecast/) which is a ShoutCast streaming server in Java (GPL)
* if we need encryption and it is not available in one of the existing software products we may build an own streaming format, a [short example](http://www.csee.umbc.edu/~pmundur/courses/CMSC691C/Server.html) is available which does include encryption neither

## Responsible Developer
* Christian
* Sebastian
