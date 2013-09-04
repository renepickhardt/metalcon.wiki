## Prerequisites
As we need JMagick which is currently released in version 6.4.0 we have to use the legacy version 6.4.0 of ImageMagick also. So we have to download the source code of [Image Magick 6.4.0](http://downloads.jmagick.org/6.4.0/ImageMagick-6.4.0-0.tar.gz) and compile it.

Download [JMagick 6.4.0](http://downloads.jmagick.org/6.4.0/jmagick-linux-6.4.0-Q8.tar.gz) including the JAR file and library files.

Make sure to install the libraries for the image formats you want to support:
* JPEG: libjpeg8-dev
* PNG: libpng12-dev
* TIFF: libtiff4-dev

and also some additional libraries
* compression: zlib1g-dev
* c routines: libglib2.0-dev
* Magick core: libMagickCore4

found in the [blog post of Sree](http://srijiths.wordpress.com/2012/02/17/installing-imagemagick-in-ubuntu-11-04/).
extract the source archive and switch to the directory extracted.

## Installation
In the source directory run  
`./configure --with-quantum-depth=8`  
to configure ImageMagick using 8 bit per pixel

Call  
`make`  
to compile ImageMagick and then  
`sudo make install`  
to install it on your system.

Verify a proper installation via  
`identify -version`

You should see
>Version: ImageMagick 6.4.0 09/04/13 Q8 http://www.imagemagick.org  
>Copyright: Copyright (C) 1999-2008 ImageMagick Studio LLC

Now you have to make the JMagick libraries available on your system:
Copy the extract files into '/usr/local/lib/' via  
`sudo cp *.so /usr/local/lib/`