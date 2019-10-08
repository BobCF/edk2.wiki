## Overview
This page is going to discuss what have been done to improve edk2 build performance and what need to do in the future to further improvement. 
- Compare the build time of building OvmfPkg (edk2: 22e7523) with BaseTools (edk2-stable201811 tag + SHA-1: 073a76 and SHA-1: 7c3a1e) and BaseTools(master edk2: 22e7523). Between edk2-stable201811 and edk2 master (22e7523), there are multiple performance improvement related patches committed between edk2-stable201811 and edk2 master head version:
    - SHA-1: b3497b. BaseTools: AutoGen and GenFds share the parser data.
    - SHA-1: 2f818e. BaseTools: Replace the sqlite database with list
    - SHA-1: 4e3757. BaseTools: Optimize string concatenation
    - SHA-1: bf9e63. BaseTools: Customize deepcopy function.
    - SHA-1: db01c8e3..1a624dd7. BaseTools: Enable Multiple Process AutoGen
    - SHA-1: 05217d. BaseTools: Enable the /MP option of MSVC compiler
    - SHA-1: b1e27d. BaseTools: Fixed issue in MultiThread Genfds function
    - SHA-1: cc01b26e053c..8189be6fd7d7: Python3 migration
    - SHA-1: 22e75231aee6: Remove the unnecessary operation of renaming a file.
    - SHA-1: 0075ab2cec50: remove unnecessary calls of os.exist
    - SHA-1: bc9e4194cf3e: Improve GetDependencyList function
- Analysis the most time consuming steps in build process based on edk2 master head.
    - Algorithm of evaluating Library Instance
    - Algorithm of evaluating Pcd Settings
    - Algorithm of evaluating module dependency
    - Algorithm of parsing metadata file
    - Algorithm of multiple process autogen 
    - Algorithm of make scheduler
    - Actions in module's makefile
- What can be done to improve build performance further

### Profiling tools
cProfile

profile-viewer (https://pypi.org/project/profile-viewer/)

### Target Platform
OvfmIa32X64

`build -p OvmfPkg\OvmfPkgIa32X64.dsc -a IA32 -a X64 t VS2015x86 -y report.txt`
### Build Machine Configuration
- Processor: i7-6700 CPU @ 3.40GHz 3.41GHz
- RAM: 16 GB
- OS: Windows 10 64-bit
- Python: 2.7.15 & 3.7.1
- ToolChain: VS2015x86

## The result of improvement comparing to edk2-stable201811
### Build time
For Ovmf platform the build time reduce from 227 seconds to 132 seconds, reducing 41.85% build time. And the overhead of processing edk2 specific action reduced from 32.14% to 14.39%.

- edk2-stable201811

| Build Duration  | 00:03:47  | 100% |
| :------------- | :------------- |:--|
| AutoGen Duration  | 00:00:37  | 16.29% |
| Make Duration  | 00:02:32  | 66.96% |
| GenFds Duration  | 00:00:36 | 15.85% | 

- edk2 master

| Build Duration  | 00:02:12  | 100% |
| :------------- | :------------- |:--|
| AutoGen Duration  | 00:00:16  |12.12%|
| Make Duration  | 00:01:53  |85.60%|
| GenFds Duration  | 00:00:03 |2.27%|

### Performance Profile
- Generate the profile

`py -3 -m cProfile -o profile_master.profile BaseTools\Source\Python\build\build.py -p OvmfPkg\OvmfPkgIa32X64.dsc -a IA32 -a X64 -t VS2015x86`

- View the profile

`runsnake profile_master.profile`


## Performance Testing
References.
1. https://devblogs.microsoft.com/cppblog/how-we-test-the-compiler-performance/
Three areas of compiler performance: Compiler Throughput, Generated Code Quality, Generated Code Size.
2. [Art of Computer Systems Performance Analysis Techniques For Experimental Design Measurements Simulation And Modeling](http://www.eletrica.ufpr.br/pedroso/2014/TE816/Art_Of_Computer_Systems_Performance_Analysis_Techniques_For_Experimental_Measurements_Simulation_And_Modeling-Raj_Jain.pdf)
3. [How we test the compiler backend](https://devblogs.microsoft.com/cppblog/how-we-test-the-compiler-backend/)
4. [Incremental whole program optimization and compilation](https://ieeexplore.ieee.org/document/7863742)
5. [Performance Tests](https://devblogs.microsoft.com/cppblog/performance-tests/)
6. [Benchmarking the Ninja build system](https://david.rothlis.net/ninja-benchmark/)
7. [Make vs Ninja Performance Comparison](https://hamelot.io/programming/make-vs-ninja-performance-comparison/)
## Todo
