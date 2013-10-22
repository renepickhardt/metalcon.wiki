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
(**Middleware now**)



### Read
#### Image
Reading of thumbnails must be able base64 encoded.

##### Frontend
**Gallery**
* multiple images with a certain height -> JSON String including
 * image meta data (only relevant parts?)
 * width of the scaled image
 * image identifier
* single request for each image having a certain height using the accessor -> base64 encoded JPEG (binary)
**Detailed image view**
* single image has to be accessible via an URL fitting a certain frame -> base64 encoded JPEG (binary)

Requirements for Middleware:
* gallery data for an entity/album
 * JSON String mentioned above
* single image having a certain height
* meta data for an image
* single image fitting a certain frame
* user information for a user
 * profile picture
* number of comments for an image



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