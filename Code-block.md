**Code block** - memory block with known size used to write generated assembly instruction bytes and execute them

#### Example:

```c++
#include "asm/os/host.h"

CppAsm::Host::CodeBlock block(ptr, size);
// write instructions in block
```

#### Where:
* **ptr** - is pointer to start of block memory region
* **size** - size of block