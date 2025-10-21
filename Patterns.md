<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A pattern string is a sequence of characters that define a
[regular expression](https://en.wikipedia.org/wiki/Regular_expression).
Each pattern string has the following string format:
```
$pattern: "none" | REGEX | "any"
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

The `none` pattern will not match anything whereas the `any` pattern will match
absolutely anything including an empty string `""`.

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/PatternClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of pattern strings.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Retrieve the class reference.
	var class = fra.PatternClass()

	// Retrieve a class constant.
	var any = class.Any()
	fmt.Println(any)

	// Create a new pattern string.
	var pattern = class.PatternFromSource(`"c(.+t)"?`)
	fmt.Println(pattern)

	// Check for pattern matches.
	fmt.Println(pattern.MatchesText("caaat"))
	fmt.Println(any.MatchesText("caaat"))
	fmt.Println(pattern.MatchesText("kat"))
	fmt.Println(any.MatchesText("kat"))
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/vGEHo00Dr9S)
