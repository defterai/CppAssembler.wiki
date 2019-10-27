**Measure block** - memory block with known size used to calculate generated assembly instruction size before write them to real memory at provided location.

#### Create from address and size:

```c++
#include "asm/os/host.h"

CppAsm::Host::MeasureBlock block(ptr, size);
// write instructions in block
CppAsm::Size generatedSize = block.getSize();
```

#### Create from other block from it current write position:

```c++
#include "asm/os/host.h"

CppAsm::Host::CodeBlock block(ptr, size);
CppAsm::Host::MeasureBlock measureBlock = block.subBlock<CppAsm::Host::MeasureBlock>();
// write instructions in measure block
CppAsm::Size generatedSize = measureBlock.getSize();
```

#### Where:
* **ptr** - is pointer to start of block memory region
* **size** - size of block
* **generatedSize** - measured instructions size