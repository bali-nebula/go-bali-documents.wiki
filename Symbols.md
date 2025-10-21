<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A symbol element represents the name of a variable rather than its value.
Each symbol has the following string format:
```
$symbol: '$' identifier*
$identifier: LETTER (LETTER | DIGIT | '-')*
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/SymbolClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of symbol strings.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create a new symbol string using the module level constructor shortcut.
	var symbol = fra.SymbolFromSource(`$file-name`)
	fmt.Println(symbol.AsSource())
	fmt.Println()

	// Iterate through the characters that make up the symbol.
	var iterator = symbol.GetIterator()
	for iterator.HasNext() {
		var character = iterator.GetNext()
		fmt.Println(character)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/ES965OikdGw)
