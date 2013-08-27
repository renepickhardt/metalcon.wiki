This component provides images and is responsible for all related works like analyzing metadata, cropping images

## Requirements
+ [NewsStream] the image server should be able to provide a user avatar using a static page e.g. including the user's global key
+ [Fans] user self publication
+ [other Websites] providing content for external sites (image hosting/presentation)
+ [Venues] providing the possibility to host event pictures

## Specification
The server stores images using an unique identifier that has to be provided.  
It will store images in their original size. In addition it stores meta data that it extracts from the image file itself (e.g. geo data) but that can be extended by passing a JSON object (e.g. username), too.
The metadata will and [may] include:
* author
* timestamp
* [geo data]

There are two ways how to request images:  
You can request a single image by passing one identifier. This will lead to a response containing the image file and all meta data formatted in JSON corresponding.  
You can also request a couple of images by passing a list of identifiers, e.g. for thumbnails. This will lead to a response containing one archive file with all the images including.  
Independent from that you can request the size of the image(s) you want to retrieve.
The server will send compute a version of the file with that dimension if the width height ratio fits.
This computed version will be stored in case the dimension is retrieved again.
The server will not allow to compute versions larger than the original file.

The files will be stored with a semantic pattern and there will be directories for each size containing folders for the entities band, user, venue.

So the directory tree will look like:
* bands
 * original
       * metallica-id
 * 300x300
       * metallica-id
* users
   * original
      * john-id
   * 150x150
      * john-id
* venues
   * original
      * rar-id
   * 600x200
      * rar-id

In case a directory can get too large we think of sub directories within the entity folders and configuration files pointing to the last sub directory used and the number of files it includes.
Each create request will store the image file, make changes to the configuration file and may create a new sub directory if the old one got too large.

## Features

## Technologies
* this paper describes facebooks architecture: http://static.usenix.org/event/osdi10/tech/full_papers/Beaver.pdf but their technology is not open sourced: http://www.quora.com/Is-Facebook-going-to-open-source-Haystack

* http://highscalability.com/flickr-architecture and http://highscalability.com/blog/2012/6/20/ask-highscalability-how-do-i-organize-millions-of-images.html

## Responsible Developer
* Christian