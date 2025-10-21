<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A generator is an agent that is used for generating cryptographically secure
random values.

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/GeneratorClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the use
of generator agents.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create a new random generator using the module level constructor shortcut.
	var generator = fra.Generator()

	// Generate a random boolean.
	fmt.Println("Boolean:", generator.RandomBoolean())

	// Generate a random ordinal.
	fmt.Println("Ordinal [1..100]:", generator.RandomOrdinal(100))

	// Generate a random probability.
	fmt.Println("Probability:", generator.RandomProbability())

	// Generate random bytes.
	fmt.Println("Bytes:", generator.RandomBytes(10))
}
```

[Try it out in the Go Playground...](https://go.dev/play/p/QohWXKpE0Ll)
