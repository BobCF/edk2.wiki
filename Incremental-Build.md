# Overview
In a build process, there are multiple intermediate files generated. If the build tool re-use the intermediate files which is generated in previous build, we say it's a incremental build. BaseTools provides 3 options for incremental build. They are timestamp based incremental build, hash based incremental build and cache based incremental build. This wiki will discuss these kinds of incremental build.
# Design
For a platform build process, there are 5 phases. They are pre-build, autogen, make, genfds, postbuild. Basetools build.py implement the autogen, make and genfds phase, and leave the pre-build and post-build for platform implementation. Here I'll focus on BaseTools implemented phases.
## Timestamp based incremental build
Timestamp based incremental build re-uses the output of AutoGen phase and the output in Make phase. For Make phase, timestamp based re-use is supported by make program naturally. The quality and efficiency of incremental build in Make phase are completely depends on make program. We will discuss more for Autogen phase.

There are 2 levels of checkpoint for AutoGen phase incremental build, platform level, module level. 

Platform level checkpoint are:
* fdf file and all its include fdf files
* dsc file and its include dsc file
* all dec file
* build options (build write build options into a file). 
* PcdTokenNumber (build tool write PcdTokenNumber into a file).
* build_rule.txt 
* tools_def.txt

Module level checkpoint are:
* module inf file
* files under inf [source] section
* library inf files
* module's all header file.

Platform level checkpoints are evaluated in WorkspaceAutoGen._InitWorker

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