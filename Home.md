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
    - **frame_extractor** - extracts specific frames selected manually or a given number of frames with equidistant sampling. To manually extract frames, use the following commands when running the graphic interface:
        - _n_: jump 10 frames;
        - _N_: jump 60 frames;
        - _m_: jump 180 frames;
        - _M_: jump 360 frames;
        - _p_: jump back 10 frames;
        - _P_: jump back 60 frames;
        - _o_: jump back 180 frames;
        - _O_: jump back 360 frames;
        - _c_: save the current frame in colors (file name should be informed in the command prompt);
        - _b_: save the current frame in black&white (file name should be informed in the command prompt);
        - _z_: resize the image in colors;
        - _Z_: resize the image in black&white.
    - **[[auto_segmenter]]** - extracts contours automatically from images or videos by using a configuration file of objects of interest;
- Post processing
    - **draw_wkt** - draws any given polygon in WKT format on top of an image; can be used to verify quality of extracted data
    - **simplifier** - the segmentation extracts full contours. This tools allows for interactive or automated polygon simplification using different methods
    - **warp** - performs a perspective warp on a polygon. Can be used to project areas segmented on perspective images/videos into an orthonormal (map) perspective.