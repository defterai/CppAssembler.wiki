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

	template<>
	class Mem32<OFFSET> final : public /* implementation details */ {
		explicit constexpr Mem32(int32_t offset);
		constexpr Mem32(RegSeg segReg, int32_t offset);
		template<class BLOCK>
		ReplaceableMem32<OFFSET> write(BLOCK& block, uint8_t reg) const;
	};

	template<>
	class Mem32<BASE> final : public /* implementation details */ {
		explicit constexpr Mem32(Reg32 baseReg);
		constexpr Mem32(RegSeg segReg, Reg32 baseReg);
		template<class BLOCK>
		ReplaceableMem32<BASE> write(BLOCK& block, uint8_t reg) const;
	};

	template<>
	class Mem32<BASE_OFFSET> final : public /* implementation details */ {
		constexpr Mem32(Reg32 baseReg, int32_t offset);
		constexpr Mem32(RegSeg segReg, Reg32 baseReg, int32_t offset);
		template<class BLOCK>
		ReplaceableMem32<BASE_OFFSET> write(BLOCK& block, uint8_t reg) const;
	};

	template<>
	class Mem32<INDEX_OFFSET> final : public /* implementation details */ {
		explicit constexpr Mem32(Reg32 indexReg);
		constexpr Mem32(Reg32 indexReg, IndexScale indexScale);
		constexpr Mem32(Reg32 indexReg, int32_t offset);
		constexpr Mem32(Reg32 indexReg, IndexScale indexScale, int32_t offset);
		constexpr Mem32(RegSeg segReg, Reg32 indexReg);
		constexpr Mem32(RegSeg segReg, Reg32 indexReg, IndexScale indexScale);
		constexpr Mem32(RegSeg segReg, Reg32 indexReg, int32_t offset);
		constexpr Mem32(RegSeg segReg, Reg32 indexReg, IndexScale indexScale, int32_t offset);
		template<class BLOCK>
		ReplaceableMem32<INDEX_OFFSET> write(BLOCK& block, uint8_t reg) const;
	};

	template<>
	class Mem32<BASE_INDEX> final : public /* implementation details */ {
		constexpr Mem32(Reg32 baseReg, Reg32 indexReg);
		constexpr Mem32(Reg32 baseReg, Reg32 indexReg, IndexScale indexScale);
		constexpr Mem32(RegSeg segReg, Reg32 baseReg, Reg32 indexReg);
		constexpr Mem32(RegSeg segReg, Reg32 baseReg, Reg32 indexReg, IndexScale indexScale);
		template<class BLOCK>
		ReplaceableMem32<BASE_INDEX> write(BLOCK& block, uint8_t reg) const;
	};

	template<>
	class Mem32<BASE_INDEX_OFFSET> final : public /* implementation details */ {
	public:
		constexpr Mem32(Reg32 baseReg, Reg32 indexReg, int32_t offset);
		constexpr Mem32(Reg32 baseReg, Reg32 indexReg, IndexScale indexScale, int32_t offset);
		constexpr Mem32(RegSeg segReg, Reg32 baseReg, Reg32 indexReg, int32_t offset);
		constexpr Mem32(RegSeg segReg, Reg32 baseReg, Reg32 indexReg, IndexScale indexScale, int32_t offset);
		template<class BLOCK>
		ReplaceableMem32<BASE_INDEX_OFFSET> write(BLOCK& block, uint8_t reg) const;
	};
}
```