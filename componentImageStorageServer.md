This component provides images and is responsible for all related works like analysing meta data, cropping and rotating images.



## Requirements
+ [NewsStream] the image server should be able to provide a user avatar using a static page e.g. including the user's global key
+ [Fans] user self publication
+ [other Websites] providing content for external sites (image hosting/presentation)
+ [Venues] providing the possibility to host event pictures



## API specification

### Create
There are two ways to create an image:  
Firstly you can upload a binary image file of any image type supported by ImageMagick such as JPG, PNG, GIF or WEBP. (http://www.imagemagick.com/www/formats.html)  
You **may** pass cropping information for manual cropping then.
The server **may** rotate the image automatically using the EXIF data of the image **if you do not use cropping**.

Secondly you can pass an URL referring to an existing image.

Independent from the method you choose:
The server handles images using an unique identifier.
In addition the server **can** store additional meta data passed as JSON object.



### Read
There are two ways to read images:
Firstly you can read a single image accessed by its identifier including the meta data stored.  
If you do so you either specify the dimension of the image you want if it supposed to be delivered in a certain size or you leave out the dimension and get the image at its highest available resolution.

Secondly you can read a couple of image by passing a list including as many identifiers as you want. This list is simply a string in the request containing the identifiers as values separated by commas (aka csv). The dimensions have to be specified as width and height similar to the single image request. The request must contain one pair of dimensions which accounts for all the images in this request.
The response will be an archive file containing all the images requested.
This second retrieval method is proposed for thumbnails.

Independent from the method you choose:
You can not request a size larger than the size of the basis file (that already includes the manual cropping). If you do you will get the basis image while it will have the largest dimension available.
Upscaling will never be performed.



### Update
You can not update an image but you can update the meta data.



### Delete
You can delete an image by passing the image identifier. The image will be removed from the album automatically.



# new version
Since the Image Gallery has been nearly completed new requirements have established.
Therefore the image server component has to be redesigned.

## Image storage server
The basic image storage server will be embedded server deployed to Maven which can work with images in multiple ways. It may include methods we do **not** use but that are helpful for developers using the server.  
The focus in this service is the general purpose.

### Create
**createImage**
* identifier [String]: unique image identifier  
* metaData [String]: JSON String containing optional meta data, checked if valid JSON only
* image [InputStream]: input stream of the binary image, supporting all JMagick-supported formats installed (available for Ubuntu at least: GIF, JPEG, PNG, TIFF)
* autoRotate [boolean]: enables the auto rotation according to the EXIF information

**createImage**
* identifier [String]
* metaData [String]
* croppingInformation: cropping values will be checked for validity concerning the image
 * left [int]: distance to left border specifying where the image begins
 * top [int]: distance to upper border specifying where the image begins
 * width [int]: width of the new image frame
 * height [int]: height of the new image frame

**createImage**
* identifier [String]
* metaData [String]
* imageUrl [String]: URL to the image that will be downloaded and stored, supporting all JMagick-supported formats installed

### Read

**readImage**
* identifier [String]

**readScaledImage**
* identifier [String]
* width [int]: width of the new image frame
* height [int]: height of the new image frame
* scalingType [ScalingType]: specifies the way the image scaling should happen

#### ScalingType
* FIT: downscale image until it fits in the frame
* WIDTH: downscale image until the width matches the frame width
* HEIGHT: downscale image until the height matches frame height
* FILL: scale the image so it fits the frame - **may change aspect ratio**

**readOriginalImage**
* identifier [String]

## Image application server
The service that will run as a true web server will be the application server.
It is already specific for the Metalcon use case since it makes sure all requirements from other Metalcon services are fulfilled. This does not mean that we could not deploy it to Maven too, but there may be no need to do so.

### Create
Cropping of images is a necessary feature in Metalcon used for profile pictures.  
Metalcon may not need the application server to crop images since this could happen at client side if JavaScript is enabled. This would take load from the CPU and reduce network traffic due to the image sizes.  In fact the server **should** support cropping so Metalcon is able to gain the original image - JavaScript must still be enabled to gather the cropping information. [?]

**createImage** [?]
* identifier [String]
* metaData [String]
* croppingInformation
 * left [int]
 * top [int]
 * width [int]
 * height [int]

Metalcon does need the application server to create an image with auto rotation, as it is a nice feature for gallery images. The server **may be able** to create images without the auto rotation too, since it may not be wished by the user. [?]

**createImage**
* identifier [String]
* metaData [String]: JSON String containing meta data, checked if valid ImageMetaData
* image [InputStream]
* autoRotate [boolean]: [?] see above

Create images from URLs is a necessary feature in Metalcon.  
It enables users to
* add images from third party services such as Flickr
* post a link to a picture
* post a link having a thumbnail

JavaScript **should be** used at client side to download the images locally first to give the user a preview and to stress the image application server only if the image is really created.

**createImage**
* identifier [String]
* metaData [String]: JSON String containing optional meta data, checked if valid ImageMetaData; source URL will be added [?]
* imageUrl [String]

### Read

#### readImage
Metalcon does not need to read an image in its basic version directly. In fact Metalcon will always use scaled versions to reduce the network traffic.

**readImage**
* identifier [String]

#### readScaledImage
Metalcon uses scaled versions of images for profile pictures, the news stream, the gallery and the detailed view of an image. [?]

**readScaledImage**
* identifier [String]
* width [int]: width of the new image frame
* height [int]: height of the new image frame
* scalingType [ScalingType]: specifies the way the image scaling should happen

#### ScalingType
* FIT: downscale image until it fits in the frame
* WIDTH: downscale image until the width matches the frame width
* HEIGHT: downscale image until the height matches frame height
* FILL: scale the image so it fits the frame - **may change aspect ratio**

#### readScaledImages
Metalcon needs an additional method to read multiple images having the same size.  
The method will be used for small thumbnails to reduce the number of requests.  
Thumbails will be used in the following services/modules:
* news stream (user profile pictures)
* tab previews
 * users
 * bands
 * photos
 * venues
 * records

This method is not for the general purpose as we have to choose an archive file type and do only reduce the number of HTTP requests - which is not applicable for the embedded server.

**readScaledImages**
* identifiers [CSV String list]: identifiers of the images you want to access
* width [int]
* height [int]
* scalingType [ScalingType]

#### readScaledMetaData
Metalcon needs an additional method to read the meta data for a bunch of scaled images without retrieving the images themselves. This is for the gallery view that needs to know the widths of multiple images that will be retrieved in short. The meta data will return all the meta of the images and in addition the width the scaled image version will have. You have to pass the height only while the scaling type will be assumed being HEIGHT.

**readScaledMetaData**
* identifiers [CSV String list]
* height [int]

#### readOriginalImage
Metalcon needs to read the original image if the uploader wants to access it and **may** need it for the reporting system.

**readOriginalImage**
* identifier [String]


## Implementation details
The server stores images in their original version at least. If the image was cropped and/or rotated we will store the generated version and the cropping information in a database for retrievals.
Each retrieval that provides an image size that is not existing yet will lead to a new image file having this dimension, as we assume the hard disk space wasted to be less expensive than the CPU time to compute the file to this dimension another time.  
To compute the new version we use the basic JPEG image (already including our filters such as cropping and rotation).

We will hash the image identifiers to achieve a balanced directory tree.

So the directory tree will look like:

* hash(image-id)[0..n]
 * basis [JPEG, may be cropped and/or rotated]
     * hash.jpg
 * 150x150
     * hash.jpg
 * 300x150
 * ...
* originals
 * year of upload
     * day of upload
        * hash(user-id)[0..n]
           * hash

A database will hold the meta data of an image.



## Features

## Technologies
* [ImageMagick](technologyImageMagick)

* this paper describes facebooks architecture: http://static.usenix.org/event/osdi10/tech/full_papers/Beaver.pdf but their technology is not open sourced: http://www.quora.com/Is-Facebook-going-to-open-source-Haystack

* http://highscalability.com/flickr-architecture and http://highscalability.com/blog/2012/6/20/ask-highscalability-how-do-i-organize-millions-of-images.html

## Responsible Developer
* Christian
* Sebastian