### Source Directory Structure

First of all, we need to understand the directory organization of the source code

```
benchmark                        // performance test
cmake                            // cmake files
  ├── external                   // configuration for dependent libraries
  ├── platform                   // configuration about platforms
  └── ......
docs
  └── assets                     // assets for documents
include
  ├── falconcv.h.in              // user-oriented interface
  ├── falconcv_namespace.h.in    // namespace record
  └── version.h.in               // version record
modules                          // function implementation directory              
  ├── img_transform              // module A
  │      ├── color_convert       // function ①
  │      ├── resize              // function ②
  │      ├── warp_affine         // function ③
  │      └── ......              // other functions
  ├── fusion_api                 // module B
  ├── img_calculation            // module C
  └── ......                     // other modules
scripts                          // compile scripts for different platforms
samples                          // demo for different platforms
tests                            // unit test
third_party                      // dependent libraries
tools                            // tools for developing
  └── add_module                 // python scripts for quickly adding new functions

```

<br>

### How to add a new function

You can use the script to add a new function. The script location is `tools/add_module`. 

To use the script, You need to follow the steps below. 

**1. Install python dependencies**

```
sudo pip3 install Jinja2
```

**2. Add a new module**

```
python3 tools/add_module.py modules/<parent_module>/<child_module> <ON|OFF>
```

> parent_module: Corresponds to the folder in the modules directory.

> child_module: Corresponds to the folder in the specific function directory.

> ON|OFF: Specify whether to enable compilation by default for new modules.

**for example:**

```
python3 tools/add_module/add_module.py modules/img_transform/blur OFF
```

After executing the above command, view the changes with `git status`.

```
On branch my-work
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   cmake/FCVBuildList.cmake
	modified:   include/flycv.h.in

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	benchmark/modules/img_transform/blur_bench.cpp
	modules/img_transform/blur/
	tests/modules/img_transform/blur_test.cpp
```

1. `cmake/FalconCVBuildList.cmake` : Automatically add compile option in the file.

```
option(WITH_FCV_BLUR "Build module blur" OFF)
```

2. `include/falconcv.h.in` : The header file automatically added to the user-oriented file.

```
#cmakedefine WITH_FCV_BLUR

#ifdef WITH_FCV_BLUR
#include "modules/img_transform/blur/interface/blur.h"
#endif
```

3. View the generated module directory structure.

```
modules/img_transform/blur
    ├── include
    │   └── blur_common.h
    ├── interface
    │   └── blur.h
    └── src
        ├── blur.cpp
        └── blur_common.cpp

interface： user-oriented header files directory
include：   internal header files directory
src：       implementation directory
```



4. `tests/modules/img_transform/blur_test.cpp` : unit test file.

5. `benchmark/modules/img_transform/blur_bench.cpp` : performance test file.

<br>

**The above is all you have to do, and then you can fully focus on writing functional code.**

<br>

### Unit Test

### Benchmark Test