<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A collator is an agent that can be used to compare two generic values for
equality or ranking order.  The collator may be configured to limit recursive
comparisions to a specific maximum depth.

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/CollatorClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of collator agents.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create a new collator agent using the module level constructor shortcut.
	var collator = fra.Collator[any]()

	// Collate two strings.
	var s1 = "No, I'm first!"
	var s2 = "No, I'm first!"
	fmt.Println(collator.CompareValues(s1, s2))
	fmt.Println(collator.RankValues(s1, s2))

	// Collate two arrays.
	var a1 = []int{1, 2, 3}
	var a2 = []int{1, 3, 2}
	fmt.Println(collator.CompareValues(a1, a2))
	fmt.Println(collator.RankValues(a1, a2))
}
```

[Try it out in the Go Playground...](https://go.dev/play/p/k5IbkZTiPtf)
