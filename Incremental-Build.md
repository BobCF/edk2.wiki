# Overview
In a build process, there are multiple intermediate files generated. If the build tool re-use the intermediate files which is generated in previous build, we say it's a incremental build. BaseTools provides 3 options for incremental build. They are timestamp based incremental build, hash based incremental build and cache based incremental build. This wiki will discuss these kinds of incremental build.
# Design
For a platform build process, there are 5 phases. They are pre-build, autogen, make, genfds, postbuild. Basetools build.py implement the autogen, make and genfds phase, and leave the pre-build and post-build for platform implementation. Here I'll focus on BaseTools implemented phases.
## Timestamp based incremental build
Timestamp based incremental build re-uses the output of AutoGen phase and output in Make phase. For Make phase, timestamp based re-use is support by make program naturally. 
## Hash based incremental build
## Cache based incremental build
# Implementation
## Timestamp based incremental build
## Hash based incremental build
## Cache based incremental build
# Testing
## Timestamp based incremental build
## Hash based incremental build
## Cache based incremental build
# Conclusion
# Thought on current status