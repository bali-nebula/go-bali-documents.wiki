<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
A duration is a primitive element that represents a duration of time consistent
with the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standard.
Each duration has the following string format:
```
$duration: "~P" (WEEKS | (YEARS? MONTHS? DAYS? ('T' HOURS? MINUTES? SECONDS?)?))
```
The source of this format is Bali Document Notation™ (Bali) defined
[here](https://github.com/bali-nebula/go-document-notation/blob/main/v3/syntax.cdsn).

Each duration consists of one or more of the following parts:
 * _years_ - the number of years the duration spans
 * _months_ - the number of months the duration spans
 * _weeks_ - the number of weeks the duration spans (only if an exact amount)
 * _days_ - the number of days the duration spans
 * _hours_ - the number of hours the duration spans
 * _minutes_ - the number of minutes the duration spans
 * _seconds_ - the number of seconds the duration spans

![UML Diagram](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/DurationClassModel.jpg)

### A Quick Example
To whet your appetite, here is some short example code that demonstrates the
use of durations.

```go
package main

import (
	fmt "fmt"
	fra "github.com/bali-nebula/go-bali-documents/v3"
)

func main() {
	// Retrieve the class reference.
	var class = fra.DurationClass()

	// Retrieve a class constant.
	var millisecondsPerWeek = class.MillisecondsPerWeek()

	// Create some new durations.
	var duration = class.DurationFromSource("~P1Y2M3DT4H5M6.789S")
	fmt.Println(duration)
	var weeks = class.Duration(3 * millisecondsPerWeek)
	fmt.Println(weeks)

	// Retrieve the parts of the first duration.
	fmt.Println(duration.GetYears(), "year")
	fmt.Println(duration.GetMonths(), "months")
	fmt.Println(duration.GetDays(), "days")
	fmt.Println(duration.GetHours(), "hours")
	fmt.Println(duration.GetMinutes(), "minutes")
	fmt.Println(duration.GetSeconds(), "seconds")
	fmt.Println(duration.GetMilliseconds(), "milliseconds")
}
```
[Try it out in the Go Playground...](https://go.dev/play/p/rd3eRkN0MM1)
