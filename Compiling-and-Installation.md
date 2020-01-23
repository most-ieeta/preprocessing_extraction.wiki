These apps were tested on Windows and Linux x64 systems; however the whole toolset used (libraries, building tools and use of standard c++) is system-agnostic and should work fine on other operating systems.

## Dependencies
In order to build the apps, you need the following libraries:
* OpenCV 4.0+
* Geos 3.6+ (C API interface)
* CMake 3.0+

## Linux systems

### Installing Dependencies

Dependencies can be installed in a blank installation of Ubuntu-based systems with the following command:
`apt install libgeos-dev cmake`

Proceed with building OpenCV 4.0+ according to https://docs.opencv.org/4.1.2/d7/d9f/tutorial_linux_install.html.

The default package `libopencv-dev` on Ubuntu uses a 3.x version with an incompatible API of OpenCV.

### Building the applications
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

## Windows systems (using Visual Studio) 

### Installing Dependencies

1. Install the vcpkg package manager as described in https://docs.microsoft.com/en-us/cpp/build/vcpkg?view=vs-2019

1. After installing and building vcpkg, open a command line prompt and run **vcpkg integrate install** to make Visual Studio locate vcpkg header files and binaries

1. Open a command line prompt and install OpenCV and Geos using vcpkg. Sample installation commands are:

* vcpkg install OpenCV   
* vcpkg install Geos

If you are running 64-bits versions, then you should use:

* vcpkg install OpenCV:x64-windows
* vcpkg install Geos:x64-windows

Note: if you miss this step, Visual Studio will suggest the install commands you should run when you generate the CMake Cache of your files. Such installation tips are presented when the CMakeLists.txt file is open.

Note 2: to run auto_segmenter for videos, you must have a FMP4 codec installed.

### Building the applications

1. Open Visual Studio create a clone of the GitHub _most-ieeta/preprocessing_extraction_ repository (File -> New -> Repository. Then in Local Git Repositories, choose Clone and enter the full URL of GitHub _most-ieeta/preprocessing_extraction_ repository).

1. Choose the Release configuration (use the configuration drop box and choose manage configurations, if the release is not available).

1. Run Generate Cache for Most in the Project menu

1. Build using the options available in the Build menu. Then, the executable files are generated in the configured output folder.
