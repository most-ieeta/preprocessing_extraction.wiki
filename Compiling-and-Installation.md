So far, these apps were only tested on Linux x64 systems; however the whole toolset used (libraries, building tools and use of standard c++) is system-agnostic and should work fine on other operating systems.

## Dependencies
In order to build the apps, you need the following libraries:
* OpenCV 4.0+
* Geos 3.6+ (C API interface)
* CMake 3.0+

These dependencies can be installed in a blank installation of Ubuntu-based systems with the following command:
`apt install libgeos-dev cmake`

Proceed with building OpenCV 4.0+ according to https://docs.opencv.org/4.1.2/d7/d9f/tutorial_linux_install.html.

The default package `libopencv-dev` on Ubuntu uses a 3.x version with an incompatible API of OpenCV.

## Building the applications (Linux systems)
In order to build the applications, you need to perform 3 steps:

1. Download the repository  
`git clone git://most-ieeta/preprocessing_extraction.git`

1. Update the geometry submodule
`git submodule update --init --recursive`

1. Create a build directory and instruct `cmake` to create the makefiles  
`mkdir preprocessing_extraction/build && cd preprocessing_extraction/build && cmake ..`

1. Build the files with make  
`make`

This should create all the applications on the package on the build folder. You may want to add the build folder to the path environment variable; or to copy the files to your user `bin` folder.