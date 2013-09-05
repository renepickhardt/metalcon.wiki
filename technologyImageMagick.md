## Prerequisites
As we need JMagick which is currently released in version 6.4.0 we have to use the legacy version 6.4.0 of ImageMagick also. So we have to download the source code of [Image Magick 6.4.0](http://downloads.jmagick.org/6.4.0/ImageMagick-6.4.0-0.tar.gz) and compile it.

Download the source code of [JMagick 6.4.0](http://downloads.jmagick.org/6.4.0/jmagick-6.4.0-src.tar.gz).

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

Now you switch to the JMagick source code directory an call again  
`./configure --with-quantum-depth=8`  

and then  
`make all`  
to compile JMagick. Install it via  
`sudo make install`  
as your next step.

To make Eclipse aware of JMagick you can either import the JAR file that has been created during the installation of JMagick and can be found in:  
>/usr/local/lib/jmagick-6.4.0.jar  

or you can use Maven.

To include JMagick via Maven use the following dependency:  
```
<dependency>  
	<groupId>jmagick</groupId>  
	<artifactId>jmagick</artifactId>  
	<version>6.6.9</version>  
</dependency>
```

If you do so please notice that the version numbers do not match and some functions shown in Eclipse are not available on your system in the legacy version of ImageMagick that you have installed.

In addition you have to add JMagick to the java library path.  
For Eclipse you can do this in the run configuration. Just add  
>-Djava.library.path=/usr/local/lib/  

to the VM arguments field in the tab 'Arguments'.  
Source: http://stackoverflow.com/questions/3553415/jmagick-error-when-trying-to-load-a-file-unsatisfiedlink

In any other use case you will have to set the environment variable `LD_LIBRARY_PATH` e.g. by appending  
>LD_LIBRARY_PATH DEFAULT=/usr/local/lib/  
to your '.pam_environment' file.  
**Do not forget to relog after that.**