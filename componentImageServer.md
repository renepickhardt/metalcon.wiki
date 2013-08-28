This component provides images and is responsible for all related works like analyzing metadata, cropping images

## Requirements
+ [NewsStream] the image server should be able to provide a user avatar using a static page e.g. including the user's global key
+ [Fans] user self publication
+ [other Websites] providing content for external sites (image hosting/presentation)
+ [Venues] providing the possibility to host event pictures

## API specification

### Create
To create an image you need to send the image binary to the image server.
The server stores images using an unique identifier that has to be provided.  
**You will get an error notification if you pass an identifier that is already used.**

In addition the server will store meta data that is getting extracted from the image itself but that **can** be extended by passing additional information as JSON object.  
**You will get an error notification if you pass additional meta data that is not a JSON object.**

The image server does support an **optional** cropping, but as this is a hard task to do fully automatically you need to provide four points to specify the image's new dimension. The cropping information has to be valid within the image's boundary.  
**You will get an error notification if you pass cropping information that is invalid.**

### Read
You can read images at two different ways.  
At first you can read a single image by passing one image identifier. In this case the response will be a multi-part response including the image itself and the meta data as JSON object.  
Secondly you can read a couple of image by passing a list including as many identifiers as you want. The response will be an archive file containing all the images requested then. This second retrieval method is proposed for thumbnails.  
**You will get an error notification if there is no image for (one of) the identifier(s) passed.**

Independent from the method you choose you **may** specify the dimension of the file(s) you want to retrieve. You can not request a size larger than the size of the original image. In case of a cropped image the cropping information will determine the maximum size.  
**You will get an error notification if you pass an invalid identifier.**

**You will get an error notification if the image requested has been reported.**

### Delete
You can delete an image by passing the image identifier.  
**You will get an error notification if there is no image with such identifier.**

### Metadata

#### public
* timestamp
* numViews
* rating
* author (see wikicommon)
* uploader (see wikicommon)
* license
* geo data
* description
* linked entities
 * venue
 * band
 * user (image coordinates)

#### private
* uploader's IP address
* reported


- TODO: report image abuse? album aggregation?

## Implementation details
The server stores images in their original version at least. If the image was cropped we will store the cropped version and the cropping information in a database for retrievals.
Each retrieval that provides an image size that is not existing yet will lead to a new image file having this dimension, as we assume the hard disk space wasted to be less expensive than the CPU time to compute the file to this dimension another time.  
In case of a cropped image we will use the original file and the cropping information from the database to compute the new version.  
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

Our database will contain not only the cropping information but the meta data extracted and provided separately.

## Features

## Technologies
* this paper describes facebooks architecture: http://static.usenix.org/event/osdi10/tech/full_papers/Beaver.pdf but their technology is not open sourced: http://www.quora.com/Is-Facebook-going-to-open-source-Haystack

* http://highscalability.com/flickr-architecture and http://highscalability.com/blog/2012/6/20/ask-highscalability-how-do-i-organize-millions-of-images.html

## Responsible Developer
* Christian