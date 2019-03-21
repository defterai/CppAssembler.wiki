```c++
namespace CppAsm
{
	template<class T>
	struct TypeBitsMask;

	template<class REG>
	class ReplaceableReg final : public ReplaceableBits<REG, TypeBitsMask<REG>::value>;

	typedef ReplaceableBits<IndexScale, TypeBitsMask<IndexScale>::value> ReplaceableIndexScale;

	template<AddressMode MODE = OFFSET>
	class ReplaceableMem32;

	template<>
	class ReplaceableMem32<OFFSET> final : public Replaceable {
		using Replaceable::Replaceable;
		template<class REG>
		constexpr ReplaceableReg<REG> getOtherReg() const;
		constexpr ReplaceableValue<int32_t> getOffset() const;
	};

	template<>
	class ReplaceableMem32<BASE> final : public Replaceable {
		constexpr ReplaceableMem32(Offset offset, bool espBase);
		template<class REG>
		constexpr ReplaceableReg<REG> getOtherReg() const;
		constexpr bool canReplaceBaseReg() const;
		template<class REG>
		constexpr ReplaceableReg<REG> getBaseReg() const;
	};

	template<>
	class ReplaceableMem32<BASE_OFFSET> final : public Replaceable {
		constexpr ReplaceableMem32(Offset offset, bool espBase, bool byteOffset);
		template<class REG>
		constexpr ReplaceableReg<REG> getOtherReg() const;
		constexpr bool canReplaceBaseReg() const;
		constexpr bool isByteOffset() const;
		template<class REG>
		constexpr ReplaceableReg<REG> getBaseReg() const;
		constexpr ReplaceableValue<int32_t> getDWordOffset() const;
		constexpr ReplaceableValue<int8_t> getByteOffset() const;
	};

	template<>
	class ReplaceableMem32<INDEX_OFFSET> final : public Replaceable {
		template<class REG>
		constexpr ReplaceableReg<REG> getOtherReg() const;
		template<class REG>
		constexpr ReplaceableReg<REG> getIndexReg() const;
		constexpr ReplaceableIndexScale getIndexScale() const;
		constexpr ReplaceableValue<int32_t> getOffset() const;
	};

	template<>
	class ReplaceableMem32<BASE_INDEX> final : public Replaceable {
		template<class REG>
		constexpr ReplaceableReg<REG> getOtherReg() const;
		template<class REG>
		constexpr ReplaceableReg<REG> getBaseReg() const;
		template<class REG>
		constexpr ReplaceableReg<REG> getIndexReg() const;
		constexpr ReplaceableIndexScale getIndexScale() const;
	};

	template<>
	class ReplaceableMem32<BASE_INDEX_OFFSET> final : public Replaceable {
		constexpr ReplaceableMem32(Offset offset, bool byteOffset);
		template<class REG>
		constexpr ReplaceableReg<REG> getOtherReg() const;
		constexpr bool isByteOffset() const;
		template<class REG>
		constexpr ReplaceableReg<REG> getBaseReg() const;
		template<class REG>
		constexpr ReplaceableReg<REG> getIndexReg() const;
		constexpr ReplaceableIndexScale getIndexScale() const;
		constexpr ReplaceableValue<int32_t> getDWordOffset() const;
		constexpr ReplaceableValue<int8_t> getByteOffset() const;
	};

	template<MemSize SIZE, class T>
	class ReplaceableOptimizedImm : public ReplaceableValue<typename detail::ImmSizeOptimize<SIZE, T>::type> {};

	template<MemSize SIZE, class T>
	class ReplaceableExtendedImm : public ReplaceableValue<typename detail::ImmSizeExtend<SIZE, T>::type> {};

	template<JmpSize SIZE>
	class FwdLabel;

	template<>
	class FwdLabel<LONG> final : public Replaceable {
		typedef Addr offset_type;
		static const int offset_size = sizeof(offset_type);
		template<class BLOCK>
		bool bind(BLOCK& block, Addr newAddr) const;
		template<class BLOCK>
		bool bind(BLOCK& block) const;
	};

	template<>
	class FwdLabel<SHORT> final : public Replaceable {
		typedef int8_t offset_type;
		static const int offset_size = sizeof(offset_type);
		template<class BLOCK>
		bool bind(BLOCK& block, Addr newAddr) const;
		template<class BLOCK>
		bool bind(BLOCK& block) const;
	};
}
```