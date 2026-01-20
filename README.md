CloudCompare
============

Homepage: http://www.cloudcompare.org/

[![GitHub release](https://img.shields.io/github/release/cloudcompare/trunk.svg)](https://github.com/cloudcompare/trunk/releases)
[![Build Status](https://travis-ci.org/CloudCompare/CloudCompare.svg?branch=master)](https://travis-ci.org/CloudCompare/CloudCompare)
[![Releases](https://coderelease.io/badge/CloudCompare/CloudCompare)](https://coderelease.io/github/repository/CloudCompare/CloudCompare)

Introduction
------------

CloudCompare is a 3D point cloud (and triangular mesh) processing software. It is open source software (GPL).

It was originally designed to perform comparison between two 3D points clouds (such as the ones obtained with a laser scanner) or between a point cloud and a triangular mesh. It relies on a specific octree structure that enables great performances in this particular function. It was also meant to deal with huge point clouds (typically more than 10 millions points, and up to 120 millions with 2 GB of memory).

The project also includes **ccViewer**, a lighter standalone viewer for point clouds and meshes.

Features
--------

*   **Point Cloud & Mesh Processing**: Extensive set of tools for editing and processing 3D data.
*   **Comparison**: Specialized algorithms for cloud-to-cloud and cloud-to-mesh distance computation.
*   **Performance**: Optimized octree structure for handling massive datasets.
*   **Extensibility**:
    *   **Standard Plugins**: PCL (Point Cloud Library), Poisson Surface Reconstruction, RANSAC, Canupo, M3C2, and more.
    *   **GL Plugins**: SSAO (Screen Space Ambient Occlusion), Eye Dome Lighting (EDL), etc.
    *   **IO Plugins**: Support for various file formats including LAS/LAZ, E57, FBX, and others.

Download & Compilation
----------------------

Supported OS: Windows, Linux, and Mac OS X.

You can download the latest official releases from the [CloudCompare website](http://www.cloudcompare.org/) or [GitHub Releases](https://github.com/cloudcompare/trunk/releases).

For instructions on how to compile CloudCompare from source, please refer to the [BUILD.md](BUILD.md) file.

Documentation
-------------

*   [Official Wiki](http://www.cloudcompare.org/doc/wiki/)
*   [User Forum](http://www.cloudcompare.org/forum/)

Contributing
------------

If you want to help us improve CloudCompare or create a new plugin you can start by reading the [Contributing Guide](CONTRIBUTING.md).

Supporting the project
----------------------

If you want to help us in another way, you can make donations via [donorbox](https://donorbox.org/support-cloudcompare). Thanks!

<a href='https://donorbox.org/support-cloudcompare' target="_blank"><img src="https://d1iczxrky3cnb2.cloudfront.net/button-medium-blue.png"></a>
