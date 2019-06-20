# Overview
In a build process, there are multiple intermediate files generated. If the build tool re-use the intermediate files which is generated in previous build, we say it's a incremental build. BaseTools provides 3 options for incremental build. They are timestamp based incremental build, hash based incremental build and cache based incremental build. This wiki will discuss these kinds of incremental build.
# Design
For a platform build process, there are 5 phases. They are pre-build, autogen, make, genfds, postbuild. Basetools build.py implement the autogen, make and genfds phase, and leave the pre-build and post-build for platform implementation. Here I'll focus on BaseTools implemented phases.
## Timestamp based incremental build
Timestamp based incremental build re-uses the output of AutoGen phase and the output in Make phase. For Make phase, timestamp based re-use is supported by make program naturally. The quality and efficiency of incremental build in Make phase are completely depends on make program. For AutoGen phase, the purpose of this method is to try to skip the step of creating autogen.c, autogen.c and the step of creating makefile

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

Platform level checkpoints are evaluated in WorkspaceAutoGen._InitWorker function. That is to calculate out the latest modification time of those checkpoint files, and save that time (platform timestamp) in WorkspaceAutoGen object.

Module level checkpoints are evaluated in Module.CreateMakeFile function. That is to write all the checkpoint files as a list into "AutoGenTimeStamp" file.

As we mentioned above, the purpose of this method is to skip creating autogen.c, autogen.h and makefile, the CanSkip() function will be called in ModuleAutogen.CreateCodeFile and ModuleAutoGen.CreateMakeFile functions. The CanSkip() logic is as follow:
1. If "AutoGenTimeStamp" does not exist, return False
2. If the platform timestamp is bigger than "AutoGenTimeStamp" modification time, return False.
3. Get timestamp of each file list in "AutoGenTimeStamp" file, if there is one timestamp bigger than "AutoGenTimeStamp" modification time, return False
4. Otherwise return True.
5. Since in one build process, all the checkpoints file do not change, we use a global variable gSikpAutoGenCache to cache the result of CanSkip().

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