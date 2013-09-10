## API specification

### Create

#### Image
There are two ways to create an image:
Firstly you can upload a binary image file (of any image type supported by ImageMagick).
You **may** pass cropping information for manual cropping then.
The server **may** rotate the image automatically using the EXIF data of the image.

Secondly you can pass an URL referring to an existing image.

Independent from the method you choose:
The server handles images using an unique identifier.
Each image must be part of an album.
You have to pass additional meta data that extends the EXIF data of the image to have meta data that is altogether according to the image meta model. Meta data passed separately overrides the EXIF data.

**Does this happen for binary files only?** How do we know the license and so on? Do we have to know?
**What do we allow to override?** Timestamp of creation? Author?

The first image of an album gets the album cover automatically.

#### Album
To create an album you need to pass the album title and **may** pass a description. In addition you need to pass the identifier of the user owning the album.   
The album will then be empty and images can be inserted separately.



### Read
#### Image
Reading of thumbnails must be able base64 encoded.

#### Album
You can read the album information by passing the album identifier.



### Update
#### Album
You can update the editable part of the album meta data model.

This includes:
* title
* description



### Delete
#### Album
You can delete an album by passing its identifier.  
**This will delete all images the album includes.**



### Metadata models

#### Image
**To be provided by user when creating (Middleware)**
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