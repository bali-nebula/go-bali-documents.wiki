<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A spectrum is an _implicit_ sequence that captures an infinite range of discrete
string values.  The endpoints in the spectrum may be inclusive or exclusive.
Because a spectrum contains an infinite number of string values it cannot be
interated over.

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/SpectrumClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of spectrums.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Create some number spectrums using the module constructor shortcut.
	var names = fra.Spectrum[fra.NameLike](
		fra.Inclusive,
		fra.NameFromSource("/nebula/classes/abstract"),
		fra.NameFromSource("/nebula/types"),
		fra.Inclusive,
	)
	fmt.Println(names)

	var quotes = fra.SpectrumClass[fra.QuoteLike]().Spectrum(
		fra.Inclusive,
		fra.QuoteFromSource(`"A"`),
		fra.QuoteFromSource(`"Fe"`),
		fra.Exclusive,
	)
	fmt.Println(quotes)

	var versions = fra.Spectrum[fra.VersionLike](
		fra.Exclusive,
		fra.VersionFromSource("v1.2.3"),
		fra.VersionFromSource("v2"),
		fra.Exclusive,
	)
	fmt.Println(versions)
}
```

[Try it out in the Go Playground...](https://go.dev/play/p/NkuBdcJ-eE-)
