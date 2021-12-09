# Configuring and Installing OpenCV for RGB-D RTK

Follow this tutorial to install OpenCV 3.4.10 as a prerequisite for RGB-D RTK.
The steps below were tested on an **Ubuntu 20.04** system.

## 1. Install all OpenCV dependencies
`sudo apt-get build-dep libopencv-dev`

## 2. Install CMake and CMake-gui
`sudo apt-get install cmake-qt-gui`

## 3. Download OpenCV Extra/Contrib source code
[Download the source code](https://github.com/opencv/opencv_contrib/archive/refs/tags/3.4.10.zip)
of OpenCV Extra/Contrib (extra modules for OpenCV used by our project).
Extract the file to a known directory (e.g. `/home/your_user/Lib/opencv_contrib/`)

## 4. Download OpenCV source code
[Download the source code](https://github.com/opencv/opencv/archive/3.4.10.zip)
OpenCV.
Extract the file to a known directory (e.g. `/home/your_user/Lib/opencv/`)

## 5. Install OpenCV:
In the Linux terminal, enter the OpenCV source code directory (step 4).
Create the directory in which the binary files will be compiled:

`mkdir Release`

Enter this directory and run CMake-GUI:
```
cd Release
cmake-gui ..
```

Click `Configure`, select `Unix Makefiles`, `Use default native compilers` and click `Finish`.
Wait until the initial CMake configuration for the project finishes.
Then, follow these instructions
- Change `Eigen3_dir` to `/usr/local/share/eigen3/cmake` (this may not be necessary in your system)
- Check the "Advanced" option and search for `CMAKE_CXX_FLAGS`. Add `--std=c++17` to this variable
- Uncheck `BUILD_JAVA`
- Uncheck `BUILD_PACKAGE`
- Uncheck `BUILD_PERF_TESTS`
- Uncheck `BUILD_TESTS`
- Uncheck `BUILD_opencv_java_bindings_generator`
- Uncheck `BUILD_opencv_js_bindings_generator`
- Uncheck `BUILD_opencv_python3`
- Uncheck `BUILD_opencv_python_bindings_generator`
- Uncheck `BUILD_opencv_python_tests`
- Check `OPENCV_ENABLE_NONFREE`
- In `OPENCV_EXTRA_MODULES_PATH`, insert the path of the "modules" directory that is within the source code directory of OpenCV Extra/Contrib of step 3. (that would be `/home/your_user/Lib/opencv_contrib/modules`)
- Uncheck `WITH_1394`
- Uncheck `WITH_FFMPEG`
- Uncheck `WITH_GSTREAMER`
Click `Configure` and wait. Then, click `Generate`.
Close the CMake-GUI window and back in the terminal, compile the OpenCV source code:

`make -j2`

This process might take some time to finish. When it does, install the generated libraries
into the system directory:

`make install`