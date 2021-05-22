Revision: 22 Published: 2020-12-23

These instructions are for building ROS 2 dashing, eloquent, foxy, and rolling and ROS 1 melodic using OpenEmbedded release series dunfell (Yocto 3.1), gatesgarth (Yocto 3.2), or the yet to be released hardknott (Yocto 3.3) on a 64-bit build machine running Ubuntu bionic (18.04). There is also support for building images for the TurtleBot 3 Waffle Pi using ROS 1 melodic. The build machine should be a workstation-class PC with a minimum of 8 GB memory and ~100GB of free disk space, ideally on a separate SSD disk; however, the more processors and memory the build machine has the faster the builds will be.

An overview of OpenEmbedded/Yocto can be found in the Yocto Project Overview and Concepts Manual.

Additional information on meta-ros can be found in Superflore OE Recipe Generation Scheme.

If you are new to OpenEmbedded, please follow the instructions in the section below. If you already are familiar with OpenEmbedded and have an existing project to which you'd like to add a ROS distro, please jump to the next section.