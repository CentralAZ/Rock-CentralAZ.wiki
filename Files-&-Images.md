**********************************************
**NOTICE**! :bangbang: 

:clock10: THIS DOCUMENT IS SCHEDULED FOR DELETION. 

You can find this material in the [Referencing Files and Images](http://www.rockrms.com/Rock/BookContent/16/16#referencingfilesandimages) section of the [101 Launchpad book](http://www.rockrms.com/Rock/BookContent/16/16#referencingfilesandimages).

**********************************************

There are two ways to fetch (reference) files and images from BLOB storage, using `GetFile.ashx` or `GetImage.ashx` passing either the ID or GUID as shown in this example:

    GetFile.ashx?guid=735A97A3-7A9A-4D3F-BE86-B3874E85E141
or

    GetImage.ashx?id=3

The final reference might look like this `<img src="GetImage.ashx?id=3" alt='logo'>`

Using the `GetFile.ashx` handler to fetch large files is fast and efficient because the file is streamed from the storage asynchronously and is not loaded into memory to do so.

Using the `GetImage.ashx` handler gives you some additional features such as resizing, rotating, and caching (such transformations).  To rotate an image simply pass `rotate` with the number of degrees.  To resize an image, simply pass `height` and `width` parameters or `maxheight` and `maxwidth`.  Using the later will maintain the aspect ratio while using the former will force the image into the provided dimensions.

    # rotate
    GetImage.ashx?guid=735A97A3-7A9A-4D3F-BE86-B3874E85E141&rotate=45

    # resize
    GetImage.ashx?id=3&height=200&width=300

Image resizing and rotation is provided by the [ImageResizer](http://imageresizing.net/docs/reference) project.
