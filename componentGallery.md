## Gallery view
This view displays all images the gallery contains having the same height fitting the window width.

### Middleware requests
1. readGalleryData(galleryIdentifier, height): gallery meta data including url and width for all preview images
2. readGalleryPreview(imageIdentifier, height): preview image and preview image meta data

### Gallery meta data

    {
        "gallery": {
            "name": "",
            "timestamp": "",
            "user": {
                "name": "",
                "url": "",
                "imageUrl": ""
            },
            "size": ""
        },
        "images": [
            {
                "url": "",
                "width": ""
            },
            ...
        ]
    }

## Preview image meta data

    {
        "image": {
            "title": "",
            "description": "",
            "numComments": "",
            "url": "",
            "user": {
                "name": "",
                "url": "",
                "imageUrl": ""
            }
        }
    }
