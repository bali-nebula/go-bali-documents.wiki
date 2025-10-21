<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A quote string is a sequence of characters that define a quoted string.
Each quote string has the following string format:
```
$quote: '"' CHARACTER* '"'
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

It has the same format as the intrinsic Go string type but is more specialized
in its purpose.

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/QuoteClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of quote strings.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create a new quote string using the module level constructor shortcut.
	var quote = fra.QuoteFromSource(`"Hello, 世界!"`)
	fmt.Println(quote.AsSource())
	fmt.Println()

	// Iterate through the characters that make up the quote.
	var iterator = quote.GetIterator()
	for iterator.HasNext() {
		var character = iterator.GetNext()
		fmt.Println(character)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/4HeUZOWfvnk)
