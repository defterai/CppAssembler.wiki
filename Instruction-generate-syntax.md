

#### Instruction generate syntax: 

*Archetype*::*Instruction*<*Modifier*>(*CodeBlock*, *Param1*, *Param2*, ...);

#### Where:
* **Archetype** - archetype name  (_required_)
* **Instruction** - generate instruction name  (_required_)
* **Modifier** - additional instruction modifiers (_optional_)
* **CodeBlock** - code block where generated instruction is send (_required_)
* **Param1**, **Param2**, ... - instruction parameters (_optional_)

#### Example (for x86 archetype with i686 instruction set):

```c++
using namespace CppAsm;

X86::i686::Nop(block);
X86::i686::Ret(block, S8(4));
X86::i686::Mov<X86::WORD_PTR>(block, X86::EDX, X86::Mem32<X68::BASE>(X86::EAX));
```