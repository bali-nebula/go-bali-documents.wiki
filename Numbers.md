<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A number is a primitive element that represents a mathematical complex number
that maps to the [Riemann Sphere](https://en.wikipedia.org/wiki/Riemann_sphere).
Each number has the following string format:
```
$number: POLAR | RECTANGULAR | IMAGINARY | REAL
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

A complex number is composed of a real and an imaginary part which may be
represented in one of two ways:
 * _rectangular form_ - with a real `x` and imaginary `y` coordinate like `3+4i`
 * _polar form_ - with a real magnitude and imaginary angle like `5e^~πi`

The number elements support all of the standard mathematical operations on
complex numbers.  And since the north and south poles of the sphere map to
infinity (∞) and zero (0) respectively, the mathematical operations may include
dividing by zero which is equal to infinity.

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/NumberClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of numbers.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Retrieve the class reference.
	var class = fra.NumberClass()

	// Retrieve a class constant.
	var infinity = class.Infinity()
	fmt.Println(infinity)

	// Create some new numbers.
	var five = class.Number(5)
	fmt.Println(five)

	// Divide by infinity and zero.
	var zero = class.Quotient(five, infinity)
	fmt.Println(zero)
	fmt.Println(class.Quotient(infinity, infinity)) // This is undefined.
	fmt.Println(class.Quotient(five, zero))
	fmt.Println(class.Quotient(zero, zero)) // This is undefined.
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/RAVa89W7VUP)
