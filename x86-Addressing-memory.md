```c++
namespace CppAsm::X86
{
	enum IndexScale : uint8_t {
		SCALE_1 = 0b00,
		SCALE_2 = 0b01,
		SCALE_4 = 0b10,
		SCALE_8 = 0b11,
	};

	enum AddressMode {
		OFFSET,			// segment:[offset]
		BASE,			// segment:[base_reg]
		BASE_OFFSET,		// segment:[base_reg+offset]
		INDEX_OFFSET,		// segment:[scale*index_reg+offset]
		BASE_INDEX,		// segment:[base_reg+scale*index_reg]
		BASE_INDEX_OFFSET	// segment:[register+index_reg*multiplier+offset]
	};

	template<AddressMode MODE = OFFSET>
	class Mem32;
}
```