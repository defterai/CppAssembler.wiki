Replaceable types can be used to change already written instruction operands (registers, immediate values).
Forward jump can't be implemented without this feature, because in first assembly generation pass offset to jump point is unknown.  

```c++
namespace CppAsm
{
	class Replaceable { 
		explicit constexpr Replaceable(Offset cbOffset);
		constexpr Offset getCbOffset() const;
	};

	template<class T>
	class ReplaceableValue : public Replaceable {
		void replace(Os::CodeBlock& block, const T& value) const;
		T read(Os::CodeBlock& block) const;
	};

	template<class T>
	struct TypeBitsMask;

	template<class T, T MASK = TypeBitsMask<T>::value>
	class ReplaceableBits : public Replaceable {
		constexpr ReplaceableBits(Offset cbOffset, uint8_t bitOffset);
		void replace(Os::CodeBlock& block, const T& value) const;
		T read(Os::CodeBlock& block) const;
	};
}
```