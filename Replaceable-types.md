**Replaceable types** - used to change already written instruction operands (registers, immediate values, offsets).
Forward jump can't be implemented without this feature, because in first assembly generation pass offset to jump point is unknown. 

To simplify logic replaceable types in most cases can't change instruction type, addressing mode or allocated space for write parameter value. High level code should be responsible for allocate enough space on first pass to replace value to desired value when it will be known.

```c++
namespace CppAsm
{
	class Replaceable { 
		explicit constexpr Replaceable(Offset cbOffset);
		constexpr Offset getCbOffset() const;
	};

	template<class T>
	class ReplaceableValue : public Replaceable {
		template<class BLOCK>
		void replace(BLOCK& block, const T& value) const;
		template<class BLOCK>
		T read(BLOCK& block) const;
	};

	template<class T>
	struct TypeBitsMask;

	template<class T, T MASK = TypeBitsMask<T>::value>
	class ReplaceableBits : public Replaceable {
		constexpr ReplaceableBits(Offset cbOffset, uint8_t bitOffset);
		template<class BLOCK>
		void replace(BLOCK& block, const T& value) const;
		template<class BLOCK>
		T read(BLOCK& block) const;
	};
}
```