# auto_segmenter

This tools allows for automatic segmentation of images or videos. This program detects the largest contour detected for the provided image, or for each frame of the provided video.
Below, you will find the common use-cases and how to configure filter files.

Image/video type supported: all open-cv compatible image types. Most common image formats are supported (jpg, png, tif, bmp, pgm), and most common video formats are supported, provided you have a codec installed (mp4, mov, avi).

## Usage
In order to use the auto_segmenter, we have a few mandatory switches and some optional.

Mandatory switches:
- `-i` / `-v`: indicates wheter input media is an `i`mage or `v`ideo file. One of these options must be provided; both options cannot be provided at the same time
- `-m file.ext` / `--media file.ext`: provides input media file to process
- `-f file.ext` / `--filter file.ext`: filter input file. more details can be seen on the [Filter File Section](#filter-file)

Note that the mandatory switches do not specify an output, and thus if you don't use any output switches the program will not generate an output.
All switch groups below are optional.

Output switches:
- `-o file.ext` / `--output file.ext`: outputs the original media together with the detected contour. If the original media is an image (`-i` flag), then the output will be an image. If the original media is a video (`-v` flag), then the output will be a video with each frame segmented.
- `-p file.wkt` / `--poly file.wkt`: outputs the extracted contour as a WKT file - [Well-known text representation of geometry](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry). If the input is an image, the file will contain just one line. If the input is a video, the file contains one Polygon per line, and each line represents one of the sequential frames of the video.

Other switches:
- `-h`, `--help`: shows help about the command line interface
- `--filter_help`: shows help about the configuration of filter files
- `-b arg`, `--blur arg`: blurs the image/frame by `arg` before segmentation. This has no effect on the output files, but a small blur can lead to more natural borders.

## Filter file
The filter file is a text file containing a set of commands, one per line, that will guide the auto segmenter about what to consider as an object of interest and what to consider as background. Any lines beggining with # will be ignored and can be used as comments.

The filter file will be used to provide seeds for the edge detection algorithms; thus you are not expected to provide clear points on the boundary. If you provide points that are surely inside and surely outside of the shape, even in a small number, a good edge could be found.

Each line must have the following structure:
`object filter parameters`

Where `object` is a single character. `Object` can be either `b` for `b`ackground (not interested) or `f` for `f`oreground (object of interest). This determines if the pixels in the following filter will be attributed to the "inside" (if `f`) or the "outside" (if `b`) of the object.

The `filter` parameter is also a single character denoting the filter rule to be used to determine what points. The software currently has the following rules:
- `p`: `p`oint rule. This rule takes two parameters, x and y. This filter can be used on semi-stationary videos or stationary images where you know that some part of the image is not on the object of interest path or part of it.  
Here we have two examples of usage:  
`f p 80 40`: this line indicates that we have a `f`oreground (inside object), defined by a `p`oint at coords `x=80` and `y=40`  
`b p 0 0`: this line indicates that we have a `b`ackgroun (outside object), defined by a `p`oint at coords `x=0` and `y=0`
- `r`: `r`ectangle rule. This rule takes two parameters, x1 y1 x2 y2. This filter can be used on semi-stationary videos or images where you know that a part of the media will not be in the path, or will not be used by the object; or if there is some area that is part of the object at all times. It will consider all points inside a rectangle defined by points (x1, y1) and (x2, y2) as inside or outside our region of interest.  
Here we have two examples of usage:  
`f p 100 110 120 140`: this line indicates that we have a `f`oreground (inside object), defined by a `r`ectangle at coords between `(100, 110)` and `(120, 140)`. It is important to notice that we are not defining the whole object as the rectangle; but only that this rectangle is inside the object.  
`b p 0 0 1280 40`: this line indicates that we have a `b`ackground (outside object), defined by a `r`ectangle between `(0, 0)` and `(1280, 40)`. This means that on a 1280 x 960 pixel image, the whole top row of 40 pixels are not on the path and are never part of our object of study.
- `h`: `h`sv color filtes. This filters by color, using the HSV color space ([HSL and HSV](https://en.wikipedia.org/wiki/HSL_and_HSV)). In order to eliminate noisy single pixels, we also allow for a use of openings performed on the result. The parameters here can be visualized and determined on the `hsv` application on this repository.  
The filter consists of seven parameters:
  - openings: the number of openings to be performed after thresholding for the selected color
  - h_low, s_low, v_low: the lower values to be considered as part of the thresholding process
  - h_high, s_high, v_high: the higher values to be considered as part of the thresholding process

Some examples of valid HSV filters:
`f h 5 0 0 123 180 28 141`: denotes a `f`oreground (inside object), with an `h`sv filter. The filter takes values between `(0, 0, 123)` and `(180, 28, 141)` - so any Hue (0 to 180), 0 to 28 Saturation ("grey"-ish, not much color saturation) and 123 to 141 Value (half-way between very dark and very clear). After finding the pixels, peform a 5-radius opening to remove noisy single pixels. This filter was used to segment smoke. It generated the following sample of colors to be defined as smoke.
[[images/auto_segmenter/hsv_smoke.png]]

`f h 3 0 69 0 7 255 255`: denotes a `f`oreground (inside object), with an `h`sv filter. The filter takes values between `(0, 69, 0)` and `(7, 255, 255)` - so a red-like Hue (0 to 7), 69 to 255 Saturation (somewhat stronger color) and 0 to 255 Value (any value). This filter was used to segment fire and burned areas. It generated the following colors to be defined as fire and burned area.
[[images/auto_segmenter/hsv_flame.png]]