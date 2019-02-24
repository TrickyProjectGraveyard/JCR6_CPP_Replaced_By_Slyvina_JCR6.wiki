Compatibility for the zlib compression method requires a different library which is included in this repository, but not automatically loaded when including the jcr6 core.

~~~c++
#include "jcr6_zlib.hpp"
~~~

That line should at least allow you to link to this library.

~~~
void JCR_InitZlib()
~~~
And calling that function will set up and register zlib compression into the JCR6 core.

Please note that this driver needs "zlib" as a dependency in order to compile, so it must be installed properly. Now I only tested the zlib dependency as a static library, meaning I compiled and merged it entirely into my programs (I hate shared objects), how well this will work out by calling zlib from an .so/.dylib/.dll file has never been tested.