This component provides images and is responsible for all related works like analysing meta data, cropping images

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

In addition the server will store meta data that is getting extracted from the image itself but that **can** be extended by passing additional information as JSON object according to our image meta data model below.  
**You will get an error notification if the request altogether does not contain all fields required.**

The image server supports an **optional** cropping if you provide four points to specify the image's new dimension. The cropping information has to be valid within the image's boundary.

The server also supports an **optional** rotation of the image if you pass the rotation flag. In this case the rotation happens automatically according to the EXIF data if this is necessary at all.

The first image of an album gets the album cover automatically.

#### Album
To create an album you need to pass the album title and **may** pass a description. In addition you need to pass the identifier of the user owning the album.   
The album will then be empty and images can be inserted separately.



### Read

#### Image
You can read images at two different ways.  
At first you can read a single image by passing one image identifier. In this case the response will include the image itself and the meta data as JSON object according to our image meta data model.  
Secondly you can read a couple of image by passing a list including as many identifiers as you want. The response will be an archive file containing all the images requested then. This second retrieval method is proposed for thumbnails.

Independent from the method you choose you must specify either the dimension of the file(s) you want to retrieve or pass the original image flag to retrieve the original image. You can not request a size larger than the size of the basic file, that already includes the manual cropping.

#### Album
You can read the album information by passing the album identifier. The response will be a JSON object according to the album meta data model.



### Update

#### Image
You can not update an image but you can update some of the meta data if you pass a JSON object according to the editable part of the image meta data model.

#### Album
You can update some of the meta data of an album by passing a JSON object according to the editable part of the album meta data model.



### Delete

#### Image
You can delete an image by passing the image identifier. The image will be removed from the album automatically.

#### Album
You can delete an album by passing an album identifier.  
**This will delete all images the album includes, also.**

### Metadata

#### Image
**To be provided by user when creating (Middleware)**
* [editable] rating
* author
 * name
 * user identifier [optional]
 * timestamp of creation
* uploader
 * user identifier
 * IP address
* license
* [editable] title [optional]
* [editable] description [optional]
* [editable] linked entities [optional]
 * venue
 * band
 * user (image coordinates) [optional]
* [editable] geo data passed by user, determined by IP address [optional]

**Determined at server side when creating**
* timestamp of upload
* [editable] number of views
* [editable] geo data [if GPS tag available in EXIF data]

#### Album
* [editable] title
* [editable] description [optional]
* owner identifier
* list containing the identifiers of all images in the album



### Abuse reporting

#### Create
You can report the abusing of an image by passing the identifier of the user reporting, the identifier of the image and a reason.

#### Read
You can retrieve a JSON object containing the identifiers of all images reported.  
You can also retrieve further report information for a reported image by passing its identifier, also encoded in JSON.

Report information does include:
* number of reports
* list with report entities
 * timestamp of the report
 * identifier of the user who reported
 * reason

## Implementation details
The server stores images in their original version at least. If the image was cropped and/or rotated we will store the generated version and the cropping information in a database for retrievals.
Each retrieval that provides an image size that is not existing yet will lead to a new image file having this dimension, as we assume the hard disk space wasted to be less expensive than the CPU time to compute the file to this dimension another time.  
To compute the new version we use the basic JPEG image (already including our filters such as cropping and rotation).

We will hash the image identifiers to achieve a balanced directory tree.

So the directory tree will look like:

* hash(image-id)[0..n]
 * basis [JPEG, may be cropped and/or rotated]
 * 150x150
 * 300x150
 * ...
* originals
 * year of upload
     * day of upload
        * hash(user-id)[0..n]
           * user-id

Our database will contain not only the cropping information but also the meta data extracted and provided separately.

## Features

## Technologies
* this paper describes facebooks architecture: http://static.usenix.org/event/osdi10/tech/full_papers/Beaver.pdf but their technology is not open sourced: http://www.quora.com/Is-Facebook-going-to-open-source-Haystack

* http://highscalability.com/flickr-architecture and http://highscalability.com/blog/2012/6/20/ask-highscalability-how-do-i-organize-millions-of-images.html

## Responsible Developer
* Christian