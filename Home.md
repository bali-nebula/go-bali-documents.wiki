<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
This project provides a powerful framework for manipulating documents containing
Bali Document Notation™ ("Bali" for short).  It integrates the classes found in the
[go-essential-primitives](https://github.com/craterdog/go-essential-primitives) and
[go-essential-composites](https://github.com/craterdog/go-essential-composites)
projects with "smart" versions of the classes that were generated in the
[go-document-notation](https://github.com/bali-nebula/go-document-notation)
project.  It provides the foundation for the Bali Nebula™ technology pyramid.

[![Pyramid](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/Pyramid.jpg)](https://github.com/orgs/bali-nebula/repositories)

The module includes the following packages:
 * `elements` - a set of immutable elemental class types that add higher level
   functionality and constraints to the primitive Go data types.
 * `sequences` - a set of immutable sequential class types that add higher level
   functionality and constraints to the primitive Go string and array types.
 * `ranges` - a set of generic (parameterized) range class types that handle
   both discrete and continuous ranges of implicit values.
 * `collections` - a set of generic (parameterized) collection class types that
   provide the commonly needed collections when writing high-level applications.
 * `agents` - a set of agent class types that operate on the types of classes
   defined above.

![UML Package Model](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/PackageModel.jpg)

To view the details of a particular package or class defined in this module,
click on the links listed in the side bar in the upper right corner [↗️](Home)
of this page.

Each of the classes defined in these packages is defined using the Crater Dog
Coding Conventions found [here](https://github.com/craterdog/go-development-tools/wiki/Coding-Conventions).

### Module Interface
The following UML diagram shows the public constructor functions defined for
each package contained in the module.

![UML Module Constructor Functions](https://raw.githubusercontent.com/wiki/bali-nebula/go-bali-documents/docs/images/ModuleConstructorFunctions.jpg)

The module interface exports these functions as a way to promote the class
constructors—defined in each package—to the module level as universal
constructor functions making them easier to use.
