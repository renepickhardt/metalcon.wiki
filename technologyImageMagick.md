## Prerequisites
As we need JMagick which is currently released in version 6.4.0 we have to use the legacy version 6.4.0 of ImageMagick also. So we have to download the source code and compile it.

Make sure to install the libraries for the image formats you want to support:
* JPEG: libjpeg8-dev
* PNG: libpng12-dev
* TIFF: libtiff4-dev

and also some additional libraries
* compression: zlib1g-dev
* c routines: libglib2.0-dev

found in the [blog post of Sree](http://srijiths.wordpress.com/2012/02/17/installing-imagemagick-in-ubuntu-11-04/).
extract the source archive and switch to the directory extracted.

## Installation
In the source directory run
```./configure --with-quantum-depth=8```
to configure ImageMagick using 8 bit per pixel

Call  
```make```
to compile ImageMagick and then
```sudo make install```
to install it on your system.