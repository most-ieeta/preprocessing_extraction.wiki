# segmenter

This tools allows for manual segmentation of images.
Below, you will find the common use-cases.

Image type supported: all open-cv compatible image types. Most common image formats are supported (jpg, png, tif, bmp, pgm)

## Usage
In order to open a file, use `./segmenter image.jpg` (on *nix systems) or `segmenter.exe image.jpg` (on Windows systems).

You will be presented with the image slightly darkened:
[[images/segmenter/0_launch.png]]

On this image, note the top bar. This bar can assume values 0 or 1. You will use 0 (background) to mark points that are not of interest, and use 1 (foreground) to mark points that are of interest.

At the beggining, make some clicks on the big ice shelf, or the sea. While the image won't change, the console will generate some output confirming the clicks if you wish to ascertain. The console output is optional and not necessary for operation.

The console will display some messages like the following:

```
Clicked. (x, y, cur_obj) = (613, 891, 0)
Clicked. (x, y, cur_obj) = (1164, 730, 0)
Clicked. (x, y, cur_obj) = (1238, 1449, 0)
```

The first line represents a click at coordinates (613, 891) marking 0 (background).

Then, we can change object on the bar to 1 (object of interest):
[[images/segmenter/1_change_object.png]]

And the proceed to inform one or more points inside the object of interest.
```
Clicked. (x, y, cur_obj) = (967, 954, 1)

```

Since we have now informed at least one foreground and one background point, we can see the detected contour. We can verify that there are some broken pieces of ice surrounding our object of study that were incorrectly attributed to it. We can switch the bar back to 0 (background) and click on them - you don't have to click on the exact border, the finer contour should be detected.

[[images/segmenter/2_ROI.png]]


```
Clicked. (x, y, cur_obj) = (1156, 1200, 0)
Clicked. (x, y, cur_obj) = (1154, 1170, 0)
Clicked. (x, y, cur_obj) = (1154, 1218, 0)
Clicked. (x, y, cur_obj) = (994, 831, 0)
Clicked. (x, y, cur_obj) = (1164, 1271, 0)
```

After this, we define that the image was correctly segmented.

[[images/segmenter/3_refinement.png]]

We then press s (save) - this will save the largest contour (if the image has more than one, or an object with holes) - and q (quit). This will close the application.

In our example, we generated two outputs - image.pof and image.wkt. These file formats will be described below.

### WKT files
WKT files are a representation of WKT - for more information refer to [Well-known text representation of geometry](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry)

Basically, in our case, the file is constitued by a `POLYGON ((` mark, followed by the coordinates (x y) of all pixels on the contour finishing back on the first point (duplicated), followed by `))`.

For example:
`POLYGON ((904 771, 903 772, 902 772, 901 773, 900 774, ......... 907 773, 906 772, 905 772, 904 771))`

### POF files
POF are points-files. They are a simple representation of the extracted contour that should be easy to be processed or used by any other application.

Each line is composed of a pair of integers (x y) that correspond to a point on the contour. For example:
```
904 771
903 772
902 772
901 773
900 774
```