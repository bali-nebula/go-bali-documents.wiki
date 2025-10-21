<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A stack is a collection that provides _last-in-first-out_ (LIFO) semantics. They
are often used during recursive processing and therefore allow a maximum capacity
to be set.

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/StackClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of stacks.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create a new empty stack using the module constructor shortcut.
	var stack = fra.Stack[string]()
	fmt.Println(stack)

	// Add some values to it.
	stack.AddValue("Jack")
	fmt.Println(stack)
	stack.AddValue("King")
	fmt.Println(stack)
	stack.AddValue("Queen")
	fmt.Println(stack)

	// Remove the top value from the stack.
	var top = stack.RemoveLast()
	fmt.Println("Top:", top)
	fmt.Println(stack)

	// Remove all values from the stack.
	stack.RemoveAll()
	fmt.Println(stack)
}
```

[Try it out in the Go Playground...](https://go.dev/play/p/Xr0EO7zCkE8)
