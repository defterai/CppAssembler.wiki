Code block is core concept of library and represent memory allocated to write generated code.

There are two standard type of block available in library:
* **[[CodeBlock|Code-block]]** - block to write generated instructions in memory
* **[[MeasureBlock|Measure-block]]** - block to measure instructions size without write them into memory

Library contains some platform specific code blocks implementation to simplify invoke code from code block or allocate it by using platform specific system calls.

You can create also custom code block by extend already present code block in library