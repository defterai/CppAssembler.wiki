By using **CustomArch** helper class you can create own archetype from standard to generate all needed instructions without specify their archetype

```c++
#include "asm/arch.h"

typedef CppAsm::Arch::CustomArch<Arch1, Arch2, Arch3> MyArch;
```