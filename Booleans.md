<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A boolean is a primitive element that represents a logical boolean value.
Each boolean has the following string format:
```
$boolean: "false" | "true"
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

The boolean values support the standard logical operations plus a missing
one<sup>*</sup>:
 * `NOT a` - true if `a` is not true
 * `a AND b` - true if both `a` and `b` are true
 * `a SAN b` - true if `a` is true and `b` is not true (<sup>*</sup>sans)
 * `a IOR b` - true if either `a` or `b` or both are true (inclusive)
 * `a XOR b` - true if either `a` is true or `b` is true but not both (exclusive)

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/BooleanClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of booleans.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Retrieve the class reference.
	var class = fra.BooleanClass()

	// Retrieve a class constant.
	var t = class.True()
	fmt.Println(t)

	// Create some new booleans.
	var a = class.Boolean(false)
	fmt.Println(a)
	var b = class.BooleanFromSource("true")
	fmt.Println(b)

	// Call some logical operations.
	fmt.Println(class.Not(t))
	fmt.Println(class.And(a, b))
	fmt.Println(class.San(a, b))
	fmt.Println(class.Ior(a, b))
	fmt.Println(class.Xor(t, b))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/dfi65mafZ8R)
