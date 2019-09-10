This page is going to discuss what have been done to improve edk2 build performance and what need to do in the future to further improvement.
## Methodology
### BaseTools Code Base
I'd like to do the build time comparison of building OvmfPkg (edk2: 000ab9) with BaseTools (edk2-stable201811 tag + SHA-1: 073a76 and SHA-1: 7c3a1e) and BaseTools(master edk2: 000ab9). Between edk2-stable201811 and edk2 master (000ab9), there are multiple performance improvement related patches committed:
- SHA-1: b3497b. BaseTools: AutoGen and GenFds share the parser data.
- SHA-1: 2f818e. BaseTools: Replace the sqlite database with list
- SHA-1: 4e3757. BaseTools: Optimize string concatenation
- SHA-1: bf9e63. BaseTools: Customize deepcopy function.
- SHA-1: db01c8e3..1a624dd7. BaseTools: Enable Multiple Process AutoGen
- SHA-1: 05217d. BaseTools: Enable the /MP option of MSVC compiler
- SHA-1: b1e27d. BaseTools: Fixed issue in MultiThread Genfds function
- SHA-1: cc01b26e053c..8189be6fd7d7: Python3 migration
### Profiling tools
Python cProfile
### Target Platform
OvfmIa32X64

`build -p OvmfPkg\OvmfPkgIa32X64.dsc -a IA32 -a X64 t VS2015x86 -y report.txt`
### Build Machine Configuration
- Processor: i7-6700 CPU @ 3.40GHz 3.41GHz
- RAM: 16 GB
- OS: Windows 10 64-bit
- Python: 2.7.15 & 3.7.1
- ToolChain: VS2015x86

## Performance analysis in each phase
### AutoGen
### Make
### GenFds
## Achievements
## Todo
