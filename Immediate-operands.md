**Immediate operands** - types used to specify the size of immediate operands of instructions

```c++
namespace CppAsm
{
	template<class T>
	class Imm {
		explicit constexpr Imm(T val);
		constexpr operator T() const;
		typedef T type;
	};

	typedef Imm<int8_t> S8;
	typedef Imm<int16_t> S16;
	typedef Imm<int32_t> S32;
	typedef Imm<int64_t> S64;
	typedef Imm<uint8_t> U8;
	typedef Imm<uint16_t> U16;
	typedef Imm<uint32_t> U32;
	typedef Imm<uint64_t> U64;
}
```