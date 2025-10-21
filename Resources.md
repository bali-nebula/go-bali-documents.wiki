<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A resource is a primitive element that represents a
[uniform resource identifier](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) (aka URI).
Each resource has the following string format:
```
$resource: '<' SCHEME ':' ("//" AUTHORITY)? PATH ('?' QUERY)? ('#' FRAGMENT)? '>'
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/ResourceClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of resources.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create some new resources using the module level constructor shortcuts.
	var email = fra.Resource("<mailto:craterdog@google.com>")
	fmt.Println("Resource:", email)
	var craterdog = fra.Resource("<https://craterdog.com/About.html?sourceId=123#History>")
	fmt.Println("Resource:", craterdog)

	// Retrieve the parts.
	fmt.Println("Scheme:", craterdog.GetScheme())
	fmt.Println("Authority:", craterdog.GetAuthority())
	fmt.Println("Path:", craterdog.GetPath())
	fmt.Println("Query:", craterdog.GetQuery())
	fmt.Println("Fragment:", craterdog.GetFragment())
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/HDSnrRaFj3G)
