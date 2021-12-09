# Installing Eigen 3.4.0

Follow this tutorial to install Eigen 3.4.0 as a prerequisite for RGB-D RTK.
This version of Eigen is important to ensure that unexpected crashes occur
due to Eigen alignment issues (which should not happen with Eigen 3.4.0+ and
C++17 according to [this information](https://eigen.tuxfamily.org/index.php?title=3.4#Improvements_to_Eigen_Core)).

The steps below were tested on an **Ubuntu 20.04** system.

## 1. Download Eigen source code
[Download the source code](https://gitlab.com/libeigen/eigen/-/archive/3.4.0/eigen-3.4.0.tar.bz2)
of Eigen.
Extract the file to a known directory (e.g. `/home/your_user/Lib/eigen-3.4.0/`)

## 2. Install Eigen 3.4.0:
In the Linux terminal, enter the Eigen source code directory.
Create the directory in which the binary files will be compiled:

`mkdir Release`

Enter this directory and run these commands to install it in your system:
```
cd Release
cmake ..
sudo make install
```