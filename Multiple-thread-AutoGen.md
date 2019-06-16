## Why multiple-thread AutoGen is needed
* Performance
* Refine the AutoGen implement
## What problems need to resolved
### Dependencies
* Platform AutoGen vs Module AutoGen
* Pcd
* Global settings vs Module settings
* GenFds and Build Report
### Multiple process
* Python multiple thread vs Python multiple process
* Main process vs sub process
* Logging
* Error handling
## How to implement Multiple-thread AutoGen
* Create a data structure sharing between ModuleAutogen and Global
* Main process do:
    * Global setting evaluation
    * Create Dynamic Pcd DataBase and generate Pcd Driver's makefile, autogen.h and autogen.c
    * Schedule make
    * Generate build report
    * Create AsBuildInf
* Sub process do:
    * Evaluate the include files for a Module
    * Create Module Makefile 
    * Create Module Autogen.h and Augogen.c
* Process number
    * mp.cpu_count()/2
## How to verify and testing
* The POC code can build Ovmf platform successfully. https://github.com/BobCF/edk2/tree/MAuto2
* Performance testing
