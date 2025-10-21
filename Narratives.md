<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A narrative string is a sequence of text lines.
Each narrative string has the following string format:
```
$narrative: '"' '>' (ANY | EOL)* '<' '"'
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/NarrativeClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of narrative strings.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create a new narrative string using the module level constructor shortcut.
	var haiku = fra.NarrativeFromSource(
		`">
    Cascading Water
    Shimmering in the Moonlight
    Sweet Serenity
        -Derk Norton
<"
`,
	)
	fmt.Println(haiku)
	fmt.Println()

	// Iterate through the lines of the narrative string.
	var iterator = haiku.GetIterator()
	for iterator.HasNext() {
		var line = iterator.GetNext()
		fmt.Println(line)
	}
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/PoNextCq4B8)
