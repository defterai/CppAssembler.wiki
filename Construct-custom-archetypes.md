By using **CustomArch** helper class you can create own archetype from standard to generate all needed instructions without specify their archetype.

Custom archetypes can be combined with other and standard archetypes in the same way to simplify your code.

#### Example:
```c++
#include "asm/arch.h"

typedef CppAsm::Arch::CustomArch<Arch1, Arch2, Arch3> MyArch;
```

#### Where:
* **Arch1**, **Arch2**, **Arch3** - combined archetypes 
* **MyArch** - result custom archetype