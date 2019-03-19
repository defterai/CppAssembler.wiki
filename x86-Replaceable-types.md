```c++
namespace CppAsm
{
	template<AddressMode MODE = OFFSET>
	class ReplaceableMem32;

	template<>
	class ReplaceableMem32<OFFSET> final : public Replaceable {
	public:
		using Replaceable::Replaceable;
		template<class REG>
		constexpr ReplaceableReg<REG> getOtherReg() const;
		constexpr ReplaceableValue<int32_t> getOffset() const;
	};
}
```