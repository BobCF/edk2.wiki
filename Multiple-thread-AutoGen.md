# Why multiple-thread AutoGen is needed
## Performance
Multiple thread can improve a application's performance because by applying it, the application can maximize the usage of CPU resource. Therefore, build tool need to enable multiple-thread overall.

Build process can be split into 3 phases, AutoGen phase, Make phase and GenFds phase. AutoGen phase is mainly to evaluate all the global settings which are from build options, Dsc files, Fdf file and Dec files, and apply those global settings to modules and then generate each module's autogen.h, autogen.c and makefile; Make phase is to execute make command in each module build folder; and GenFds phase is to combine each module's binary file into FD image based on the UEFI spec.

For Make phase, we have enabled the multiple-thread because all the dependency of a module are written in module's makefile, "make" program can evaluate the module's dependency and build a module into the .efi file. There are two problems need to resolved when enable multiple-thread make. One is the dependency between Library and Module. The module build depends on library build result because edk2 use static link for .efi file, the Module's .efi file generation need library's .lib files to be ready. The other is to avoid same Library module build at the same time in different thread.
To resolve these 2 issue, the build tool has a scheduler which feed the proper module or library to the working thread so that it can make sure the module's dependent library is build before the module build and a library is only build once. 

For GenFds phase, the GenFds tool has multiple steps, Genffs for each module, GenFv and GenFd. Genffs is a action for each individual module while GenFv and GenFd are global actions. Currently, with --genfds-multi-thread build option, build tool can put genffs command into module's makefile so that genffs can run in parallel in Make phase. 

For AutoGen phase, there also 2 main steps, one is to evaluate the global settings the other is to generate files for each module. But currently, they are mixed together. So in this article, we will see how to separate these 2 steps and make the second step run in parallel.

# What problems need to resolved
## Dependencies
### Workspace AutoGen, Platform AutoGen and Module AutoGen
The relationship among WorkspaceAutoGen, PlatformAutoGen and ModuleAutoGen is mutual inclusion. 
1. In WorkspaceAutoGen object initialization function, all the PlatformAutoGen objects and ModuleAutoGen objects are created.
2. In PlatformAutoGen object initialization function, the WorkspaceAutoGen object is also one of its input parameters.
3. In ModuleAutoGen object initialization function, the WorkspaceAutoGen object is also one of its input parameters. 
4. For PlatformAutoGen and ModuleAutoGen, Some ModuleAutoGen functions call PlatformAutogen functions while some PlatformAutoGen functions need to call ModuleAutoGen functions. So ModuleAutoGen and PlatformAutoGen depends on each other. 

Actually, ModuleAutoGen don't need all the information or functions of PlatformAutoGen, the same situation applies on PlatformAutogen-WorkspaceAutoge and ModuleAutoGen-WorkspaceAutoGen as well. So we need to figure out what is the exactly information and functions needed between each pair of AutoGens. 

### PCD
The source of a PCD related information can be multiple files including build command, Dsc file, Fdf file, Inf file and Dec file; while the destination of a PCD is two, one is the Module, the other is the dynamic PCD database. So we need to evaluate a PCD setting and generate dynamci pcd database globally, and apply the final PCD settings to each module individually.

### Global settings vs Module settings
Besides the PCD, the following information are also need to evaluate globally and apply to each module individually.
* Build options 
* Module's library instances
* Basic build Information ( Arch, Target, ToolChain, Platform name and etc)

## Multiple process
### Python multiple thread vs Python multiple process
Because of python GIL, the python multiple-thread can only use one CPU core. Python multiple-thread is good for the application which is IO intensive. AutoGen phase is a Compute-intensive task, even creating makefile, autogen.c and autogen.h are IO process, calculate the content of each file takes the more time. There is a case in the POC branch shows using multiple-thread is not helpful for performance improvement.

Python multiple process is good for Compute-intensive tasks. It starts additional python interpreter to run the sub process code. So it can use more CPU resource and then build performance can be improved.

### Main process vs sub process
* In multiple-thread mode, the objects in memory can shared among threads, while in multiple-process mode, the data shared between Main process and sub process need to be pickle-able and transfer from one process to another process. 
* As mentioned above, each ModuleAutoGen has a member of PlatformAutoGen, indirectly has a member of WorkspaceAutoGen. We should not create PlatformAutoGen and WorkspaceAutoGen in each sub-process because that will cause waste and global data inconsistent. The global data should be evaluated in main process and passed to each sub-process. 
* In the main process, we'll evaluate global settings, schedule make, generate report and generate AsBuildInf, these tasks need have all AutoGen objects. In sub-process, we'll mainly handle module specific things such as apply global settings to itself, generate autogen files. That's in both main process and sub process, we need ModuleAutoGen, that also means we need platformautogen and workspaceautogen. 
* We need to resolve the conflict between item 2# and item 3#

### Multiple Process management
Besides multiple process autogen, we also have multiple thread make, and multiple thread cl.exe for VS tool chain. There is a case, under that, the basetools performance would decline because of current multiple-thread doing everything. If the CPU arch list are IA32 and X64, the X64 AutoGen phase and IA32 Make phase will overlap. During the overlap time, there will be multiple process autogen, multiple thread of make and multiple thread cl.exe running at the same time, each of them requests the max cpu resource, the cpu usage will be out of its limitation, then the basetool performance would not increase but decline.
So we have to well manage the multiple threads/process so that make the build tool have the best performance.

### Logging
Python logger module is not multiple-process safe. 

### Error handling
When a sub-process crash, the other process need to stop also.

# How to implement Multiple-thread AutoGen
## Current build process data flow diagram.
![Original Build Process Data Flow](https://github.com/BobCF/BobDocuments/blob/master/BaseTools/MultipleThreadAutoGen/BuildDataDiagram.jpg)
## AutoGen Multiple thread enabled build process data flow diagram.
![Multiple thread enabled Build Process data flow](https://github.com/BobCF/BobDocuments/blob/master/BaseTools/MultipleThreadAutoGen/BuildDataDiagramMA.jpg)
## Shared Data
The shared data is a dict including the following information. It's pickle-able data set. The shared data set define balance the size of shared data and the time cost of generating these data. The definition refer to AutoGen/DataPipe.py
* Platform PCD: a Module to Pcd object set dict. Each Pcd has the finalized Pcd default value, Pcd Type and etc. The Pcd object here is a simplified PcdClassObject class. 
* Platform Module PCD: a Pcd object set. It stores the PCD settings defined in a module scope in Dsc file.
* Module Library Instance: The Map of module to its library instances.
* Platform Build Options: Build options defined in Dsc file.
* ToolDef: ToolDef information which is filtered by current toolchain.
* Module build options: Build options defined in module scope in Dsc file.
* Platform Basic Information: Include WorkspaceDir, BuildTarget, ToolChain, BuildRuleFile, Current Arch, ArchList, Dsc File.
* Module Unique Name: The unique name for name conflict modules
* ToolChainFamily: ToolChains which is filtered by current toolchain.
* BuildRuleFamily: BuildRules which is filtered by current toolchain.
* MixedPcd: Mixed type pcd set.
* Pcd from command line: Pcd value from command line.
* Build Command: Platform build command.
* AsBuildModuleList: module list from fdf
* Global Defines: global macro from Dsc.
* Macros from command line: global macro from Command line.
* Environment variable: Environment variable
* PackageList: list of dec file.
* GuidDict: platform guids.

## Tasks in main-process and sub-process
* Main process do:
    * Global setting evaluation
    * Create Dynamic Pcd DataBase and generate Pcd Driver's makefile, autogen.h and autogen.c
    * Schedule make
    * Generate build report
* Sub process do:
    * Restore the same environment variable as main-process based on the shared data.
    * Create WorkspaceInfo object and PlatformInfo object as the interface of the shared data.
    * Evaluate the include files for a Module
    * Generate the content of Module Makefile and create that file. 
    * Generate the content of Module AutoGen.c, AutoGen.h and create those files. 
    * Generate the content of Module AsBuildInf and create that file.
## PlatformAutoGen and WorkspaceAutoGen in sub-process
In AutoGen/ModuleAutoGenHelper.py, I define WorkspaceInfo to provide the necessary interface as WorkspaceAutoGen; and defined PlatformInfo to provide necessary interface as PlatformAutoGen. The implementation of those interfaces are simpler, some of them just return the data retrieved from shared data.

## Multiple Process
### Process/Thread number
User can provide a thread number to build tool, and if not, build tool will get the system logical processor number as the thread number. In general, this number equals to the system logical processor number. 

Since in the build process there is a period that the Make phase for first arch overlap with the AutoGen phase for second arch, there will be more process request CPU resource than system logical processor number. For example, the process/thread number is 8, during that period, there would be 8 autogen process and 8 make process and 8 threads in each cl.exe.

To avoid too many process race the CPU resource, I remove the overlap of AutoGen phase and Make phase. Build tool will create the autogen files for each arch firstly and then start Make phase.

### Multiple-process logging
Multiple AutoGen processes will race the log file when "-j logfile" build option is used.

To resolve this problem, the following change can be done:
* Create a Queue to transfer the log information between processes.
* Change the EdkLogger original handler from sys.stdout/sys.stderr to QueueHandler.
* Create a thread in main process to listen the log message from main/autogen subprocesses and put the log message to the console or log file.

# How to verify and testing
## Test Strategy
Since this feature does not introduce new functionality. It's only the change of AutoGen implementation. The regression testing is enough. There will be 3 categories of regression testing:
1. Clean build regression.
2. Incremental build regression.
3. Performance regression.

## Code implementation
The POC code is in https://github.com/BobCF/edk2/tree/MAuto2. The POC code can build successfully on Ovmf, MinPlatform and Intel internal platforms.

This feature is implemented by a serial patches which cover the following aspects.
1. Separate the AutoGen.py into 3 small py files. One is for AutoGen base class, one is for WorkspaceAutoGen class and PlatformAutoGen class, and the one for ModuleAutoGen class.
2. Create a new class DataPipe to store the Platform scope settings. Create a new class PlatformInfo to provide the same interface as PlatformAutoGen. PlatformInfo class is initialized by DataPipe instance. Create a new class WorkspaceInfo to provide the same interface as WorkspaceAutoGen. WorkspaceInfo class is initialized by DataPipe instance.
3. PlatformAutoGen fill the content to DataPipe instance.
4. Change ModuleAutoGen to depends on DataPipe, PlatformInfo and WorkspaceInfo. Remove the dependency of ModuleAutoGen to PlatformAutoGen.
5. Create AutoGen Worker class to run the Module Autogen code.
6. Implement the multiple process launch code.
7. Patch for additional helpful functions.

## Testing method
I created a regression testing framework to perform the testing. https://github.com/BobCF/edk2_basetools_regression_test.
This framework can do:
* Clone repository.
* Build a specific platform twice.
* Compare the autogen files between two times build.

## Performance testing
* Perform performance testing on opensource platform and Intel internal platforms.

# Another Benefit
By implementing this feature, we have to separate the original autogen phase into 2 small sub-phase, global setting evaluation phase and module autogen phase. As such, we can cache the global settings for incremental build that will save the global setting evaluation time if user only change the module's file.
