<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A percentage is a primitive element that represents the normal meaning of a
percentage, a decimal times 100.
Each percentage has the following string format:
```
$percentage: REAL '%'
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/PercentageClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of percentages.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create some new percentages using the module level constructor shortcuts.
	var percentage = fra.Percentage(25)
	fmt.Println(percentage)
	percentage = fra.PercentageFromSource("50%")
	fmt.Println(percentage)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/1nqEgpJ0enL)
