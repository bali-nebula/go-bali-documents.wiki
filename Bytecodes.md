<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A bytecode string is a sequence of 16 bit instructions encoded with the base 16
character set:
```
['0'..'9' 'a'..'f']
```

Each instruction string has the following string format:
```
$INSTRUCTION: ':' BASE16{4}
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/BytecodeClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of bytecode strings.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create some new bytecode strings using the module level constructor shortcuts.
	var bytecode = fra.BytecodeFromSource(`'>
    :0000:1234:abcd
<'`)
	fmt.Println(bytecode)
	bytecode = fra.Bytecode(
		[]uint16{0, 1, 2, 3, 4, 5},
	)
	fmt.Println(bytecode)
	fmt.Println()

	// Iterate through the bytes for the bytecode string.
	var iterator = bytecode.GetIterator()
	for iterator.HasNext() {
		var next = iterator.GetNext()
		fmt.Println(next)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/elfd0NbKCXd)
