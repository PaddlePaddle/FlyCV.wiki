### Source Code Directory Structure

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

### How to add a new feature

### Unit Test

### Benchmark Test