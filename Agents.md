<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
Higher level programming tasks often require "tried and true" mechanisms for
interacting with and manipulating data.  The `agent` package provides classes
that help with some of these common tasks:
 * `Encoder` - An encoder is used for encoding and decoding bytes using various
 encoding mechanisms.
 * `Generator` - A generator is used for generating cryptographically secure
 random values.
 * `Controller` - A controller is used for implementing state table driven
 processing of events.
 * `Iterator[V]` - An iterator is used for traversing sequences of values of
 type `V`.
 * `Collator[V]` - A collator is used for ranking two values of type `V`.
 * `Sorter[V]` - A sorter is used for sorting a sequence of values of type `V`
 using a collator.

To view the details of a particular agent class type click on the links listed
in the side bar in the upper right corner [↗️](Home) of this page.

### Class Model
The following UML diagram shows the `ClassLike` interfaces (shown in blue)
that are defined for each agent class.  The `ClassLike` interfaces define
the _constructors_ that are used to create new instances of each class type.

![UML Class Model](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/AgentsClassModel.jpg)

The `agent` package itself defines global functions (shown in violet) for
accessing each class interface.  The global functions are the only concrete
functions defined in the package—everything else is either an abstract type or
an interface.  This is in accordance with the Crater Dog Coding Conventions
defined
[here](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).
