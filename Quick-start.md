We support most major operating systems, Here we take android and armlinux as examples, let's start quickly with a demo:

### Run in 5 minutes（Android）

**step 1:** Download release binary files from [released packages]().

**step 2:** Code as below.

create a main.cpp and copy the following code.

```
#include "flycv.h"

int main(int argc, char** argv) {
    fcv::Mat src;
    fcv::Mat dst;
    fcv::imread("user.jpg", src);
    fcv::resize(src, dst, Size(320, 180));

    return 0;
}
```

create a CMakeLists.txt and copy the following code.

```
```

**step 3:** compile on local machine

```
```

**step 4:** Run on android terminal

```
```

<br> 

### Run in five minutes（armlinux）

```
```