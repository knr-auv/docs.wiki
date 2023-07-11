# Introduction
This manual is intended to provide reader with the essential knowledge needed to work with embeded systems. If you feel that something needs to be added or explained better please don't hesitate to create pull request with changes.

# Table of Contents
1. [Requirements](#Requirements)
    - [CMake](#CMake)
    - [Project generator](#Project-generator)
2. [Example2](#example2)
3. [Third Example](#third-example)
4. [Fourth Example](#fourth-examplehttpwwwfourthexamplecom)

# Requirements
To follow further instructions you will need to download and set up software packages listed below. 

## CMake
CMake is an open-source, cross-platform family of tools designed to build, test and package software. CMake is used to control the software compilation process using simple platform and compiler independent configuration files, and generate native makefiles and workspaces that can be used in the compiler environment of your choice. In other worlds - it allows to generate projects for IDEs of your choice. 
### Installation
#### Windows
Download CMake Windows x64 installer from  [official webpage](https://cmake.org/download/). Run the installer. Please make sure that during the installation process the 'Add CMake to path variable' box is checked.
#### Other OS
It is very easy to find suitable tutorial :)
#### Verify
To check if installation was done properly type 'cmake' in terminal. You should see similar output.

<img src="https://github.com/knr-auv/docs/assets/61606536/d1aaedd1-23f2-4e08-af90-b28a7c65234f" width="500"/>

If that is not the case please make sure that CMake binary directory is added to path.

## Project generator 
CMake is supporting various generators. Generator is responsible for writing the input files for a native build system. Please see supported build systems [here](https://cmake.org/cmake/help/latest/manual/cmake-generators.7.html#cmake-generators).
Feel free to use whatever generator you want. For this tutorial I will use Ninja, lot of people are using Make though.
### Ninja installation
- [Download](https://github.com/ninja-build/ninja/releases) Ninja binary. 
- Add directory with Ninja executable to path.
In console type 'ninja'. If done correctly you should see some meaningful output.

