**Common registers** - _8_, _16_, _32_-bit general purpose registers that can be used as parameters in most assembly instructions.

```c++
namespace CppAsm::X86
{
	enum Reg8 : uint8_t {
		AL = 0b000,
		CL = 0b001,
		DL = 0b010,
		BL = 0b011,
		AH = 0b100,
		CH = 0b101,
		DH = 0b110,
		BH = 0b111
	};

	enum Reg16 : uint8_t {
		AX = 0b000,
		CX = 0b001,
		DX = 0b010,
		BX = 0b011,
		SP = 0b100,
		BP = 0b101,
		SI = 0b110,
		DI = 0b111
	};

	enum Reg32 : uint8_t {
		EAX = 0b000,
		ECX = 0b001,
		EDX = 0b010,
		EBX = 0b011,
		ESP = 0b100,
		EBP = 0b101,
		ESI = 0b110,
		EDI = 0b111
	};
}
```