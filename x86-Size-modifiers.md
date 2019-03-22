Size modifiers use to specify size of read/write memory by instruction. For most instruction it can be deduced automatically from other parameters (registers, immediate operands)

```c++
namespace CppAsm::X86
{
	enum MemSize {
		BYTE_PTR,
		WORD_PTR,
		DWORD_PTR,
		FWORD_PTR,
		QWORD_PTR,
		TBYTE_PTR
	};
}
```

#### Where:
* **BYTE_PTR** - 1 byte (8 bit)
* **WORD_PTR** - 2 bytes (16 bit or 1 word)
* **DWORD_PTR** - 4 bytes (32 bit or 2 word)
* **FWORD_PTR** - 6 bytes (48 bit or 3 words)
* **QWORD_PTR** - 8 bytes (64 bit or 4 words)
* **TBYTE_PTR** - 10 bytes (80 bit or 5 words)