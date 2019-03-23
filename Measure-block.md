**Measure block** - memory block with known size used to calculate generated assembly instruction size before write them to real memory at provided location.

#### Example:

```c++
#include "asm/os.h"

CppAsm::Os::MeasureBlock block(ptr, size);
```

#### Where:
* **ptr** - is pointer to start of block memory region
* **size** - size of block