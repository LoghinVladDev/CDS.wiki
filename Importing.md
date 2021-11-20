## Importing CDS into your project

### Importing
#### Method 1 
- Clone & Use, CDS implementation is header only
- If cloned as is, updating will be a bit difficult since it would require overwriting files at each update
#### Method 2
- Clone as submodule
Example of cloning into active git project
```bash
git submodule add https://github.com/LoghinVladDev/CDS path/in/project
```

### Usage
Include CDS Headers from /include folder, ideally, add the CDS/include folder into the make system include directories
Example with cmake

- in cmake_lists.txt
```cmake
include_directories(path/to/CDS/include)
```

- once added, in C++ source / header files
```cpp
/// code here

#include <CDS/Array> // this will include CDS Array

/// code here
```
