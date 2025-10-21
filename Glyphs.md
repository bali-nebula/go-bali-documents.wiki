<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A glyph is a primitive element that represents one 32 bit `rune` (Unicode
character).  Each glyph has the following string format:
```
$glyph: "'" (ESCAPE | ~[CONTROL]) "'"
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/GlyphClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of glyphs.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create some new glyphs using the module level constructor shortcuts.
	var glyph = fra.Glyph('😊')
	fmt.Println(glyph)
	glyph = fra.GlyphFromInteger(30028)
	fmt.Println(glyph)
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/seqm4ldFi1j)
