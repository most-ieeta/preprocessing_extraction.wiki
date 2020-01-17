# Spatio-Temporal Data Extraction wiki

Contributions are welcome!

- [[Compiling and Installation]]

## Specific application usage (use -h for a basic help):

- Extraction of data from images
    - **[[segmenter]]** - extracts contours from images data using manual input;
    - **[[auto_segmenter]]** - extracts contours automatically from images or videos by using a configuration file of objects of interest;
    - **hsv** - allows for interactive visualization of HSV color spaces to create filters for auto_segmenter.
    - **cell_extraction** - extract information from the 2D+time datasets available at http://celltrackingchallenge.net/
- Extraction of data from videos
    - **frame_extractor** - extracts specific frames selected manually (navigate in the interface using _n_ for next frame, _p_ for previous frame, _s_ to save and _q_ to quit) or a given number of frames with equidistant sampling (use the number of frames as a parameter);
    - **auto_segmenter** - extracts contours automatically from images or videos by using a configuration file of objects of interest;
- Post processing
    - **draw_wkt** - draws any given polygon in WKT format on top of an image; can be used to verify quality of extracted data
    - **simplifier** - the segmentation extracts full contours. This tools allows for interactive or automated polygon simplification using different methods
    - **warp** - performs a perspective warp on a polygon. Can be used to project areas segmented on perspective images/videos into an orthonormal (map) perspective.