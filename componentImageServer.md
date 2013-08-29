This component provides images and is responsible for all related works like analyzing metadata, cropping images

## Requirements
+ [NewsStream] the image server should be able to provide a user avatar using a static page e.g. including the user's global key
+ [Fans] user self publication
+ [other Websites] providing content for external sites (image hosting/presentation)
+ [Venues] providing the possibility to host event pictures

## API specification

This leads to following requests:
* give me the original image Z

### Create

#### Image
To create an image you need to either send the binary data of a valid image file to the image server or pass an URL to a picture somewhere on the internet. Valid image files are encoded in any format ImageMagick supports such as JPG, PNG, GIF or WEBP.  
http://www.imagemagick.com/www/formats.html

The server stores images using an unique identifier and each image **must** be part of an album, so the identifiers of the image and the album have to be passed.

In addition the server will store meta data that is getting extracted from the image itself but that **can** be extended by passing additional information as JSON object according to our meta data model below.  
**You will get an error notification if you pass additional meta data that is not according to the model or the request does not contain all required fields.**

The image server does support an **optional** cropping, but as this is a hard task to do fully automatically you need to provide four points to specify the image's new dimension. The cropping information has to be valid within the image's boundary.

The server rotates images automatically if you pass the rotation flag and a rotation is necessary according to the EXIF data.

The first image of an album gets the album cover automatically.

#### Album
To create an album you need to pass the album title and may pass a description. In addition you need to pass the identifier of the user owning the album.   
The album will then be empty and images can be inserted separately.

### Read

#### Image
You can read images at two different ways.  
At first you can read a single image by passing one image identifier. In this case the response will be a multi-part response including the image itself and the meta data as JSON object.  
Secondly you can read a couple of image by passing a list including as many identifiers as you want. The response will be an archive file containing all the images requested then. This second retrieval method is proposed for thumbnails.

Independent from the method you choose you must specify either the dimension of the file(s) you want to retrieve or pass the original image flag to retrieve the original image. You can not request a size larger than the size of the original image. In case of a cropped image the cropping information will determine the maximum size.

#### Album
You can read the album information by passing the album identifier. The response will be a JSON object according to the album meta data model.

### Update

#### Image
You can not update an image but you can update the meta data.

#### Album
You can update the album's title, description and the image identifier being the cover.

### Delete
You can delete an image by passing the image identifier.  
**You will get an error notification if there is no image with such identifier.**

### Metadata

#### Image
**To be provided by user (Middleware)**
* rating
* author
 * name
 * user identifier [optional]
 * timestamp of creation
* uploader
 * user identifier
 * IP address
* license
* title [optional]
* description [optional]
* linked entities [optional]
 * venue
 * band
 * user (image coordinates) [optional]
* geo data passed by user, determined by IP address [optional]

**Determined at server side**
* timestamp of upload
* number of views
* geo data [if GPS tag available]

#### Album
* title
* description [optional]
* owner identifier
* list containing the identifiers of all images in the album

### Abuse reporting

#### Create
You can report the abusing of an image by passing the identifier of the user reporting, the identifier of the image and a reason.

#### Read
You can retrieve a list containing the identifiers of all images reported.  
You can also retrieve further report information for a reported image by passing its identifier.

Report information does include:
* number of reports
* list with report entities
 * timestamp of the report
 * identifier of the user who reported
 * reason

## Implementation details
The server stores images in their original version at least. If the image was cropped we will store the cropped version and the cropping information in a database for retrievals.
Each retrieval that provides an image size that is not existing yet will lead to a new image file having this dimension, as we assume the hard disk space wasted to be less expensive than the CPU time to compute the file to this dimension another time.  
In case of a cropped image we will use the original file and the cropping information from the database to compute the new version.  
The files will be stored with a semantic pattern and there will be directories for each size containing folders for the entities band, user, venue.

So the directory tree will look like:

* hash(image-id)[0]
 * hash(image-id)[1]
     * 
* originals
 * year of upload
     * day of upload
        * hash(user-id)[0..n]
           * user-id

In case a directory can get too large we think of sub directories within the entity folders and configuration files pointing to the last sub directory used and the number of files it includes.
Each create request will store the image file, make changes to the configuration file and may create a new sub directory if the old one got too large.

Our database will contain not only the cropping information but the meta data extracted and provided separately.

## Features

## Technologies
* this paper describes facebooks architecture: http://static.usenix.org/event/osdi10/tech/full_papers/Beaver.pdf but their technology is not open sourced: http://www.quora.com/Is-Facebook-going-to-open-source-Haystack

* http://highscalability.com/flickr-architecture and http://highscalability.com/blog/2012/6/20/ask-highscalability-how-do-i-organize-millions-of-images.html

## Responsible Developer
* Christian