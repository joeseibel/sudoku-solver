# Swift Implementation

I first looked at Swift back in 2016. I heard that Apple had been working on a modern language to replace Objective-C
and I was intrigued to look at it. I have no experience with Objective-C or iOS development, but I have an interest in
programming languages and wanted to see what Swift had to offer. I read through the official
[The Swift Programming Language](https://docs.swift.org/latest/documentation/the-swift-programming-language/) book and
was highly impressed with the language. Coming from a Java background, I found it very easy to grasp concepts in Swift.
The book was well written and is perfect for an experienced developer who wants to learn Swift. As for the language
itself, I found that it offered all of the features that one would expect from a modern language and it even addressed
some of the pain points that I had experienced in Java. While Swift does have a community focus on iOS development, I do
find it to be a very capable general-purpose language.

## Development Setup

The Swift implementation of the solver was created as an Xcode project. I do want to convert it to a SwiftPM project
which would allow the solver to be developed on a Linux or Windows machine, but I have not done that yet. At present,
developing the Swift implementation of the solver requires a Mac.

Follow these steps on a Mac to setup a development environment:

1. Clone this repo by running `git clone https://github.com/joeseibel/sudoku-solver.git`.
2. Open the App Store, search for Xcode, and install it.
3. Launch Xcode. You may see a dialog indicating that additional components must be installed. If so, then proceed with
   the installation. You should see a dialog listing additional components to install which support Apple's various
   operating systems. The only OS component which is required for the solver is macOS.
4. Choose to open a project and select the `sudoku-solver/SudokuSolver_Swift/SudokuSolver_Swift.xcodeproj` file.
5. If you attempt to build the project by selecting **Product** -> **Build** from the main menu or pressing Command-B,
   it might fail and give the errors '*No Accounts*' and '*No signing certificate "Mac Development" found*'. This can be
   solved by either disabling signing or signing in with an Apple account.
   1. To disable signing:
      1. In the Project navigator, select the `SudokuSolver_Swift` project.
      2. Under **Targets**, select the `SudokuSolver_Swift` target.
      3. Select the **Signing & Capabilities** tab.
      4. Deselect the **Automatically manage signing** checkbox.
      5. Under **Targets**, select the `SudokuSolver_Swift_Tests` target.
      6. Select the **Signing & Capabilities** tab.
      7. Deselect the **Automatically manage signing** checkbox.
   2. To sign in with an Apple account:
      1. In the main menu, select **Xcode** -> **Settings...**.
      2. On the left, select **Apple Accounts** and then click **Sign In...**.
      3. Enter your credentials to sign in.

### Running the Solver

The `SudokuSolver_Swift` Xcode project contains a build scheme which already has a board specified for it's command line
arguments. Follow these steps to specify a different board and run the solver:

1. The center of Xcode's toolbar has a scheme selector which should be displaying the `SudokuSolver_Swift` scheme. Click
   on the scheme selector and choose **Edit Scheme...**.
2. On the left, select **Run**.
3. Select the **Arguments** tab.
4. Under **Arguments Passed On Launch**, edit the existing argument and paste in the board to solve as a sequence of 81
   digits, e.g., `010040560230615080000800100050020008600781005900060020006008000080473056045090010`.
5. Click **Close**.
6. Run the solver by either selecting **Product** -> **Run** from the main menu or pressing Command-R.

### Running the Unit Tests

To run the unit tests, either select **Product** -> **Test** from the main menu or press Command-U.

## My Experience with Swift

I really enjoyed programming in Swift. On the surface, programming in Swift feels similar to programming in Kotlin. Both
languages have a similar syntax for lambdas and optionals. They both support and promote a mostly, but not purely,
functional programming style. They both have properties, algebraic data types, extensions, and other modern features.
Coming from the JVM and already knowing Kotlin, it was a very easy transition to learn the details of Swift.

While there are surface level similarities, there are some key differences when you dig a little deeper. Swift was the
first non-JVM language that I implemented the solver in, and I noticed that Swift is not as enthusiastic about
object-oriented programming as Java is. While Swift does have classes and it is possible to create complicated Java-like
class hierarchies, Swift encourages programmers to embrace its value types over classes. I think this is a decision that
makes sense, especially since the software industry went way too overboard in its embrace of OOP back in the 90s and
early 2000s, but it does have some subtle implications about how a programmer handles the movement of data through a
program. I had to unlearn some of my Java ways of doing things as I left the world of "everything is a reference" and
embraced value semantics.

Overall, I had a fun time learning Swift. Anytime I ran into an issue in which Swift wasn't behaving the way I expected
it to, I would take a step back and really look at the issue with Swift's core design decisions in mind. At the end of
the day, anything that didn't feel intuitive really was designed well, but was running up against my Java background. I
feel that both Java and Swift have been very well designed given their different core design philosophies.

In the following sections, I talk about some of Swift's features that I think are worth mentioning. Most of these will
be features that I think make Swift a great programming language, but I will also talk about a couple pain points that I
encountered. Note that the following is not a tutorial, but I instead describe what I like or dislike about these
features and what it was like for me to use them.

### The Official Book

In my opinion, the best way to learn how to program in Swift is to read
[The Swift Programming Language](https://docs.swift.org/latest/documentation/the-swift-programming-language). It is a
very well written book and contains everything an experienced developer would need in order to become familiar with
Swift. The book assumes prior programming experience, which was great for me. It didn't try to teach me what types are
or how loops work, it simply showed me how these features work in Swift. The book is thorough, detailed, and full of
good examples.

One thing that I was very pleased about is that while the book assumes prior programming experience, it does not assume
experience with Objective-C. In fact, I found that Objective-C was referenced rather infrequently in the book even
though Swift was intended to replace Objective-C. All of the concepts were explained in a way that practically any
programmer could comprehend them.

The process of learning Swift provided an interesting contrast to learning Kotlin. When I was learning Kotlin, I found
that its documentation was well written and very easy to understand, but I was coming from a Java background, so I was
already familiar with the problems in Java that Kotlin was addressing. I honestly have no idea what learning Kotlin
would be like for a developer that wasn't experienced in Java.

Bringing things back to Swift, I was now in the place of not being experienced with the previous language. To this day,
I'm still not familiar with the pain points in Objective-C that Swift was designed to address, but that didn't really
matter. The language was so well designed and the book was so well written that I didn't just learn the syntax and
semantics of Swift features, but it often felt like I was also understanding Swift's core design decisions. The book
helped me to get the "why" behind Swift.

### Reference Counting

Swift is rare among programming languages in that it utilizes
[reference counting](https://docs.swift.org/latest/documentation/the-swift-programming-language/automaticreferencecounting)
to manage memory. This is a fundamental and key distinction between Swift and the Java world that I am used to. For the
most part, working with Swift's reference counting feels the same as working with Java's garbage collector. One can
simply allocate new objects on the heap when needed and the runtime will deallocate those objects when they are no
longer needed. However, reference counting does place an additional burden on the programmer: handling cycles.

For languages like Java that use tracing garbage collection, cycles pose no problem whatsoever as the garbage collector
can easily deallocate cycles when the objects of a cycle are no longer needed. However, this is not the case for a
reference counted language like Swift. A naively implemented cycle in Swift will never be deallocated because the
reference counts for the objects of a cycle will never reach zero. A Swift programmer must recognize the presence of a
cycle and mark some of the references as either `weak` or `unowned`. These kinds of references are not counted and it is
thus possible for an object to be deallocated even when there are `weak` or `unowned` references to that object. A
`weak` reference is always of an optional type and will be `nil` when the object is no longer available. An `unowned`
reference will instead cause a runtime error if it is accessed after the object has been released. Additionally,
closures in Swift are reference types and can contribute to cycles. These kinds of cycles can be addressed by specifying
`weak` or `unowned` references in a closure's capture list. I have not needed to use either `weak` or `unowned`
references in the solver, so in this case, working with reference counting has felt exactly like working with a garbage
collector.

I feel like I don't have a strong preference between tracing garbage collection and reference counting. The advantage of
garbage collection is that it is easier for the programmer while the advantages of reference counting is that it is more
deterministic and requires less CPU and memory resources. It makes sense to me that Apple chose reference counting for
Swift so that the battery life of devices can be extended. Garbage collection utilizes the CPU and memory more than
reference counting which does impact battery life. Perhaps garbage collected languages like Java are better suited to
server applications while reference counted languages like Swift are better suited to smart phones and smart watches.

### Value Types and Reference Types

Swift draws a clear distinction between
[value types and reference types](https://www.swift.org/documentation/articles/value-and-reference-types.html). Structs,
enumerations, and tuples are value types while classes, actors, and closures are reference types. This is similar to the
distinction between primitive types and reference types in Java. However, working with value types in Swift is much more
expansive than working with primitive types in Java.

Swift has both
[structs and classes](https://docs.swift.org/latest/documentation/the-swift-programming-language/classesandstructures/).
and the key distinction between the two is that structs are value types while classes are reference types. Let's
consider a simple example of a `Point` type that has x and y coordinates and is implemented as a struct:

```swift
struct Point {
    var x: Double
    var y: Double
}
```

As a result of `Point` being a struct which is a value type, anytime a `Point` is passed around, a copy is made. Any
modifications to the copy are not reflected on the original.

Another advantage of value types has to do with how they are stored in memory. Suppose that we have an array of
`Point`s:

```swift
let points = [
    Point(x: 0, y: 0),
    Point(x: 1, y: 1),
    // And so on...
]
```

In this example, all of the individual `Point` objects will be stored next to each other in memory. This has the
advantage that it will reduce cache misses when iterating through the `points` array. Even though `Point` could be
implemented as a class in Swift, it really does make more sense to implement it as a struct.

If I were to implement a similar `Point` type in Java, it would have to be a class and therefore be a reference type:

```java
public class Point {
    public double x;
    public double y;

    public Point(double x, double y) {
        this.x = x;
        this.y = y;
    }
}
```

Java currently does not have a way to implement a type that utilizes composition as a value type. This has real
performance implications especially if we have an array of `Point`s:

```java
var points = new Point[]{
        new Point(0, 0),
        new Point(1, 1),
        // And so on...
};
```

In this example, the `points` array is not really an array of `Point` objects. It is instead an array of references to
`Point` objects. The distinction is that while all of the references will be stored contiguously in memory, each
individual `Point` object that is referenced could be stored anywhere on the heap. They might be stored near each other,
but they might not be. If they are not stored near each other, that can result in more cache misses when iterating
through the `points` array. This is a well known limitation in Java and they are working on addressing this by adding
[value objects](https://openjdk.org/projects/valhalla/value-objects).

Due to the advantages of using value types, Swift highly encourages programmers to choose structs over classes and to
only use classes [when needed](https://developer.apple.com/documentation/swift/choosing-between-structures-and-classes).

#### Assigning to `self`

One interesting thing about value types is that it is possible to assign a value to `self` in a method of a value type.
Here is an example method that could be added to `Point` which reassigns `self`:

```swift
mutating func moveToOrigin() {
    self = Point(x: 0, y: 0)
}
```

In the solver, I mostly use this technique of assigning to `self` in custom initializers on enums. For example, this is
an initializer for the enum `SudokuNumber` which is used to convert a `Character` to a `SudokuNumber`:

```swift
init(number: Character) {
    guard let number = SudokuNumber(rawValue: number) else {
        preconditionFailure(#"Invalid character: "\#(number)", must be between "1" and "9"."#)
    }
    self = number
}
```

The fact that I was able to assign to `self` allowed me to implement this functionality as an initializer. Otherwise, I
would have had to implement this as a regular function such as this equivalent function in Kotlin:

```kotlin
fun sudokuNumber(ch: Char): SudokuNumber =
    when (ch) {
        '1' -> SudokuNumber.ONE
        '2' -> SudokuNumber.TWO
        '3' -> SudokuNumber.THREE
        '4' -> SudokuNumber.FOUR
        '5' -> SudokuNumber.FIVE
        '6' -> SudokuNumber.SIX
        '7' -> SudokuNumber.SEVEN
        '8' -> SudokuNumber.EIGHT
        '9' -> SudokuNumber.NINE
        else -> throw IllegalArgumentException("ch is '$ch', must be between '1' and '9'.")
    }
```

I also use this technique for type conversions such as converting a `Board<SudokuNumber?>` to a `Board<Cell>`:

```swift
extension Board<Cell> {
    init(toCellBoard board: Board<SudokuNumber?>) {
        self = board.mapCellsIndexed { row, column, cell in
            if let cell {
                Cell(row: row, column: column, value: cell)
            } else {
                Cell(row: row, column: column)
            }
        }
    }
}
```

Note that assigning a value to `self` is not possible for reference types such as classes.

### Collections Are Value Types

One of the very interesting design decisions that Swift made was for all of the
[standard collections](https://docs.swift.org/latest/documentation/the-swift-programming-language/collectiontypes/) to
be value types. This is very different from languages like Java or Python in which collections are reference types. The
nice thing about this is that changes to a collection in Swift only affect that specific collection in the local
function. This is so much nicer than in Java in which modifying a collection might impact any piece of code that refers
to that collection.

In Java, when passing collections around, there is often a lot of defensive programming to ensure that modifications to
a collection in one part of the code don't interfere with how that collection is used through a shared reference in
another part of the code. This is often accomplished through copying a collection or wrapping it in an unmodifiable
view. Sometimes, this can lead to unnecessarily copying a collection just to ensure that it can't be unexpectedly
modified. To demonstrate this, let's consider a simple Java class which holds on to a list:

```java
public class Holder {
    private final List<String> values;

    public Holder(List<String> values) {
        this.values = List.copyOf(values);
    }

    public void printValues() {
        IO.println(values);
    }
}
```

You'll notice that the constructor in the above example copies the list before assigning it to the `values` field. This
is important because the list that is passed into the constructor might be modified outside of `Holder` after the call
to the constructor.

Swift handles this very differently. Let's consider the equivalent example in Swift:

```swift
struct Holder {
    let values: [String]

    func printValues() {
        print(values)
    }
}
```

As you can see in the Swift version, there is no explicit copying of the `values` array. This is because Swift arrays
are value types and a semantic copy of the array is made when it is passed to `Holder`'s initializer. If other code
modifies its version of the array after creating a `Holder`, those modifications have no impact on the `values` array in
`Holder`.

The nice thing about the Swift approach is that it makes it so much easier to reason about the integrity of a
collection. If one piece of code is holding on to a collection, it is guaranteed that no other piece of code can
interfere with that collection.

#### Copy-on-Write

Since collections in Swift are value types, couldn't this lead to unnecessary copying of large collections every time
one is passed around? Isn't this terribly inefficient? Swift uses a mechanism called
[copy-on-write](https://developer.apple.com/documentation/swift/array#Modifying-Copies-of-Arrays) to ensure that a
collection is only truly copied when needed. This allows Swift to give the appearance of copying a collection every time
it is passed around while only actually copying the collection when modifications are being made.

Swift collections such as `Array`s and `String`s are struct types, but the actual data for these collections are stored
in a reference type inside the struct type. This way, when an array is passed to a function, the fields of the struct
are copied, but not the data inside. When a collection is passed around to many parts of a codebase, all of those struct
copies contain references to the same data which has not been copied.

When a modification is performed on a collection, the collection's struct will first check to see if it is the only
struct with a reference to that particular data. If the collection holds a unique reference, then the modification
proceeds normally. If the collection does not hold onto a unique reference, then the data is copied at that point and
the copy is modified.

I really like the way that Swift designed collections as value types and optimized them through the copy-on-write
mechanism. I think this elegantly solves a collection integrity issue that is found in other languages. It is so nice to
pass around and modify collections with as much ease as integers or booleans.

#### Collection Mutability

Another way that working with collections in Swift is different from working with collections on the JVM is how
mutability is expressed. In the JVM world, collection mutability is handled through types, but there is actually a lot
of variety here. In Java, the `List` interface has all of the methods for modifying a list, but it is possible to create
an unmodifiable list which will throw an exception when why trying to modify it. Kotlin does it a little differently by
having the interfaces `List` and `MutableList`, thus clearly expressing mutability in the type system. However, a `List`
in Kotlin can sometimes be cast to a `MutableList`, thus breaking the contract of the declared type. Scala is the
strictest in the JVM world by having independent sets of mutable collection types and immutable collection types. In
Scala, it is not possible to cast from an immutable collection into a mutable one. Even with this variety, since I was
coming from the JVM world, I was very used to having immutable types for collections. This is important in JVM languages
since JVM collections are reference types.

Swift does not have different types for mutable and immutable collections. This is not necessary because Swift
collections are value types and it is not possible mutate a shared collection. However, it is still valuable to express
collection mutability in order to prevent unwanted mutations within a function. This is done simply with the keywords
`let` and `var`, just like with other simple types. In this way, a Swift collection declared as a constant with a `let`
keyword really is constant and can't have its contents change. This is different from Java in which the `final` keyword
simply means that the reference is constant, but the the contents are not constant. For example, the following is
perfectly legal in Java:

```java
final var list = new ArrayList<>(List.of(1, 2, 3));
list.add(4);
```

However, the following is not legal in Swift:

```swift
let list = [1, 2, 3]
list.append(4)
```

It took a little getting used to, but I like the way that Swift handles the expression of collection mutability.

### Enumerations

One of the features that has been gaining popularity in modern programming languages is the support for Algebraic Data
Types (ADTs). Swift supports ADTs through
[enumerations](https://docs.swift.org/latest/documentation/the-swift-programming-language/enumerations/), specifically
enumerations that have associated values. It is the associated values that distinguish the enumeration type in Swift
from the enumeration type in languages like C or Java. Here is an example enumeration with associated values that comes
from the Swift book:

```swift
enum Barcode {
    case upc(Int, Int, Int, Int)
    case qrCode(String)
}
```

In this example, a `Barcode` is either a `upc` with four integer values or a `qrCode` with one string value. One of the
nice things about these kinds of enums is that it is very easy to switch on an enum value and extract all of the
individual values of each case. Here is an example switch that also comes from the Swift book:

```swift
switch productBarcode {
case let .upc(numberSystem, manufacturer, product, check):
    print("UPC: \(numberSystem), \(manufacturer), \(product), \(check).")
case let .qrCode(productCode):
    print("QR code: \(productCode).")
}
```

Switch statements in Swift must be exhaustive. This means that if a switch statement doesn't handle every case of an
enum, then the compiler will complain. I love this because I remember the days before Java had ADTs and I wrote a lot of
code that looked like this:

```java
if (productBarcode instanceof UPC upc) {
    System.out.println("UPC: " + upc.getNumberSystem() + ", " + upc.getManufacturer() + ", " + upc.getProduct()
            + ", " + upc.getCheck() + '.');
} else if (productBarcode instanceof QRCode qrCode) {
    System.out.println("QR code: " + qrCode.getProductCode() + '.');
} else {
    throw new AssertionError("Unrecognized Barcode: " + productBarcode);
}
```

Without ADTs, the compiler can't be sure that the only valid `Barcode` objects are either `UPC` or `QRCode`. This is why
the above Java example has an else which throws an exception.

#### Individual Cases Are Not Types

Even though I love ADTs and I mostly like the way that Swift implemented them as enums with associated values, I do have
one significant complaint: the individual cases of a Swift enum are not types themselves. The key downside to this is
that is not possible to type a parameter, variable, or return type as an individual case. It must be typed as the whole
enum. To demonstrate some of my complaints, let's consider the `Cell` type which is an ADT in the solver. I originally
tried to implement `Cell` like this:

```swift
enum Cell {
    case solvedCell(row: Int, column: Int, value: SudokuNumber)
    case unsolvedCell(row: Int, column: Int, candidates: Set<SudokuNumber>)
    
    // Additional initializers and methods omitted from example.
}
```

The definition of the above `Cell` type is very concise and elegant, but it suffers from two problems. First, since the
individual cases are not types themselves, it is not possible to pass around a cell object which is known to be a
`solvedCell` or known to be an `unsolvedCell`. This is very different from how the JVM languages implement ADTs as
sealed types. In Kotlin, Java, and Scala, I can pass around an `UnsolvedCell` without any problems. One common way that
I do this is to filter a list of cells to only have `UnsolvedCell` objects such as in the following Kotlin example:

```kotlin
val unsolvedCells = cells.filterIsInstance<UnsolvedCell>()
```

In this example, `cells` has the type `List<Cell>` and `unsolvedCells` has the type `List<UnsolvedCell>`. Any further
operations that I perform on objects from this new list are guaranteed at compile time to be an unsolved cell. Swift
does not have this advantage. Anytime a `Cell` is passed around in Swift, it is not known at compile time whether it is
solved or unsolved and a check must be performed.

Another problem with my first attempt at implementing `Cell` in Swift is that there is no way to ensure that validation
is performed on the associated values. While it is possible to write custom initializers for an enum which do validate
their inputs, there is no way to force users of an enum to only use an initializer and not directly create an enum
object. For example, this following code would be legal and there is no way to prevent a user of the `Cell` enum from
doing this:

```swift
let badCell = Cell.solvedCell(row: 42, column: 85, value: .one)
```

The row and column indices of 42 and 85 are invalid, but there is way to prevent such a cell from being created.

Given these two problems, the solution I chose, and one that seems common in the Swift community, was to create the
struct types `SolvedCell` and `UnsolvedCell` and then have the individual cases contain one of these types. This is an
abbreviated version of what the `Cell` type looks like now:

```swift
enum Cell {
    case solvedCell(SolvedCell)
    case unsolvedCell(UnsolvedCell)
}

struct SolvedCell {
    let row: Int
    let column: Int
    let value: SudokuNumber
    
    fileprivate init(row: Int, column: Int, value: SudokuNumber) {
        validateRowAndColumn(row: row, column: column)
        self.row = row
        self.column = column
        self.value = value
    }
}

struct UnsolvedCell {
    let row: Int
    let column: Int
    let candidates: Set<SudokuNumber>
    
    fileprivate init(row: Int, column: Int, candidates: Set<SudokuNumber>) {
        validateRowAndColumn(row: row, column: column)
        precondition(!candidates.isEmpty, "candidates must not be empty.")
        self.row = row
        self.column = column
        self.candidates = candidates
    }
}
```

With the above version of `Cell`, it is no longer possible to create an invalid cell. It is also now possible to pass
around `SolvedCell` or `UnsolvedCell` objects. However, I do find this solution to be a bit clunky and not as nice as
working with sealed types in Kotlin. My complaint isn't a major one and I still really enjoy programming in Swift even
with this clunky workaround, but I do wish that Swift enums with associated values were as nice to work with as the JVM
sealed types.

### Optionals

I only have a few things worth mentioning about
[optional values](https://docs.swift.org/latest/documentation/the-swift-programming-language/thebasics/#Optionals)
in Swift. For the most part, they work very similar to optional types found in other languages such as Java, Scala, or
Rust.

One thing worth mentioning is that there is a bit of very nice syntactic sugar that makes working with optionals a
little easier. This first shows up with how the optional type is written itself. Instead of writing `Optional`, one can
simply append a question mark (`?`) to a type to mark it as optional. For example, the following two declarations both
have the same type:

```swift
let a: Optional<String>
let b: String?
```

Another piece of syntactic sugar is that the keyword `nil` is short for the enum case `Optional.none`. In the following
example, I assign values to both `a` and `b` and the values are equivalent:

```swift
let a: Optional<String> = .none
let b: String? = nil
```

It is also possible to use
[optional chaining](https://docs.swift.org/latest/documentation/the-swift-programming-language/optionalchaining) to
access members of an optional value that might be `nil`. This is equivalent to calling the `map` function, but with much
nicer syntax. To demonstrate this, the following two statements are also equivalent:

```swift
let a = optionalString.map { $0.uppercased() }
let b = optionalString?.uppercased()
```

The last piece of syntactic sugar that I'll talk about is that it is possible to use an actual value when an optional is
expected without wrapping the actual value in the `Optional.some` case. Like before, the following two statements are
equivalent such that `a` and `b` have the same value:

```swift
let a: String? = .some("String Value")
let b: String? = "String Value"
```

All of this syntactic sugar makes working with optionals in Swift feel like working with nullable values in Kotlin, but
under the hood, optionals in Swift work more like optionals in Java, Scala, and Rust.

The last thing I'll say about Swift optionals is that it is not possible for a non-optional to not have a value. For
example, if a variable has the type `String`, then that variable will always have a valid string value and will never be
`nil`. This is very different from optionals in the JVM world. Even though Java and Scala both have an optional type, it
is still possible to assign `null` to any reference type. This means that in much of the JVM world, distinguishing
between optional and non-optional values is something that must be opted into and is possible to circumvent. However, in
Swift, distinguishing between optionals and non optionals is required by the language and cannot be worked around. I
appreciate this as it increases the level of confidence that a successfully compiled Swift program will be correct.

### Initializers

For the most part,
[initializers](https://docs.swift.org/latest/documentation/the-swift-programming-language/initialization/) in Swift work
very similar to constructors in Java. However, there are a couple minor improvements that Swift has made and one of
those minor improvements results in a significant difference.

#### Two-Phase Initialization

The first improvement I want to talk about is what Swift calls
[Two-Phase Initialization](https://docs.swift.org/latest/documentation/the-swift-programming-language/initialization/#Two-Phase-Initialization).
When Swift classes are initialized, the initialization process must first assign values to all properties introduced by
the current class, then call an initializer of the superclass, then the initializer is free to perform other operations.
This is a bit different from constructors in the JVM world in which the rule for many years has been that a constructor
must first call a constructor of the superclass before performing any other operations. This means that in the JVM,
fields of a class are initialized starting from the root class `Object` and working down the inheritance hierarchy. This
is flipped in Swift. Class properties in Swift are initialized starting from the local class and then working up the
inheritance hierarchy. This simple difference means that it is not possible to access an uninitialized property in
Swift.

One of the problems with Java is that it is possible to access uninitialized fields in rare situations. This can happen
if the constructor of a parent class calls a method that is overridden in a child class. When the overridden method is
called, it can try to access any of the class's fields even though the local fields have not been initialized yet. Here
is a Java code example that throws a `NullPointerException` even though it appears that it shouldn't:

```java
public abstract class ParentClass {
    public ParentClass() {
        printObject();
    }

    public abstract void printObject();
}

public class ObjectHolder extends ParentClass {
    private final Object obj;

    public ObjectHolder(Object obj) {
        if (obj == null) {
            throw new IllegalArgumentException("obj cannot be null.");
        }
        this.obj = obj;
    }

    @Override
    public void printObject() {
        IO.println(obj.toString());
    }
}
```

In this example, the method `ObjectHolder.printObject()` tries to access the field `obj` before it is initialized by the
constructor. Swift does not allow this. It forces `obj` to be initialized before calling the super initializer. Here is
what the equivalent code looks like in Swift:

```swift
class ParentClass {
    init() {
        printObject()
    }

    func printObject() {
        // Empty body.
    }
}

class ObjectHolder: ParentClass {
    let obj: Any

    init(obj: Any?) {
        guard let obj = obj else {
            preconditionFailure("obj cannot be nil.")
        }
        self.obj = obj
    }

    override func printObject() {
        print(String(describing: obj))
    }
}
```

Even though this example in Swift looks almost like a line-for-line translation of the Java example, it behaves very
differently. `obj` is initialized before the initializer of `ParentClass` is called, so `obj` has a value when the
`ParentClass` initializer calls `ObjectHolder.printObject()`.

I was very ecstatic when I discovered this about Swift initializers! It felt like I was more happy than I should have
been. Why was I so happy about a seemingly mundane issue that only shows up in very rare circumstances in Java? The
answer is that this problem in Java is a key reason why Java can never fully support null safety with its type system.
In the Java example, the programmer cannot say that `obj` can never be null, because it clearly is null in this example.
I ran into this issue years ago when I read this paper:
[Declaring and Checking Non-null Types in an Object-Oriented Language](https://www.microsoft.com/en-us/research/publication/declaring-and-checking-non-null-types-in-an-object-oriented-language/).
The authors were looking at adding non-null types to C# which has the same problem that Java does. The approach that
they came up with gets rather complicated when dealing with partially constructed objects.

Swift's Two-Phase Initialization solves the problem of partially constructed objects. With this problem out of the way,
it becomes much easier to use the type system to make guarantees as to which values are optional and which ones are
non-optional. When I first read the Swift Book, this was the feature that I was the most excited about. I know, I am
weird. I got excited about a feature that was pretty in the weeds and only comes into play in very rare circumstances,
but Swift had successfully removed a rather annoying corner case and I was going to celebrate it!

I do want to give Java credit because they made an effort to improve the situation in Java 25 with
[flexible constructor bodies](https://openjdk.org/jeps/513). It is now possible for a constructor to assign values to
local class fields before calling the super constructor. As long as Java developers take advantage of flexible
constructor bodies, then the problem of potentially accessing uninitialized fields goes away. However, this is something
that Java developers need to opt into since Java still supports the old standard of calling the super constructor before
doing anything else.

#### Failable Initializers

One neat feature that Swift has is something called
[Failable Initializers](https://docs.swift.org/latest/documentation/the-swift-programming-language/initialization/#Failable-Initializers).
These are useful when it is a common and expected occurrence for object initialization to fail and it would be a bit
overkill for the initializer to throw an error. A failable initializer results in an optional value, so it is very easy
to check if an initializer resulted in a valid object or if it failed and resulted in `nil`.

A good example of using a failable initializer is converting a `String` to an `Int`:

```swift
if let intValue = Int(stringValue) {
    print("intValue: \(intValue)")
} else {
    print("Cannot convert '\(stringValue)' to an Int.")
}
```

In this example, if `stringValue` can be converted to an `Int`, such as the value `"42"`, then the initializer will
return a value which will be successfully bound to `intValue`. If `stringValue` cannot be converted to an `Int`, such as
the value `"Not an Int"`, then the initializer will return `nil`. For simple cases such as this, I find that dealing
with an optional value to be much less cumbersome than catching errors.

### Protocols

[Protocols](https://docs.swift.org/latest/documentation/the-swift-programming-language/protocols) in Swift are very
similar to interfaces in Java with some key differences. Just like Java interfaces, protocols in Swift can specify
methods that need to be implemented by conforming types. However, Swift protocols can also specify initializers and
static methods that must be implemented by conforming types. This is very different from the Java world. Interfaces in
Java cannot specify required constructors. Also, when a Java interface contains a static method, it must be fully
defined in the interface and it cannot have different implementations in the various classes that implement the
interface.

#### Required Initializers

The inclusion of initializers in protocols opens up new functionality, but also introduces new restrictions. One nice
thing that it permits is that it is possible to create an instance of a protocol even when a concrete type is not known.
To demonstrate this, I'll show an example of a `Default` protocol with a required initializer. This protocol is inspired
by Rust's `Default` trait which can be used to create default values such as `0` for integers. Here is the definition of
my `Default` protocol:

```swift
protocol Default {
    init()
}
```

This simply requires that any type which conforms to `Default` must have a no-argument initializer. Now, I'll create a
few extensions to give a few types conformance to `Default`:

```swift
import Network

extension Int: Default {
    // Int already has a no-arg constructor that returns 0.
}

extension Array: Default {
    // Array already has a no-arg constructor that returns an empty array.
}

extension IPv4Address: Default {
    init() {
        self = Self.loopback
    }
}
```

The types `Int` and `Array` already have no-arg initializers that result in reasonable default values. The type
`IPv4Address` does not already have a no-arg initializer, so I created one that results in 127.0.0.1 as it's default
value.

With the `Default` protocol and the above extensions defined, it is now possible to create an instance of a generic type
that conforms to `Default`, such as in the following code:

```swift
func createDefaultValue<T: Default>() -> T {
    return T()
}

func createInstances() {
    let defaultInt: Int = createDefaultValue()
    let defaultArray: [Bool] = createDefaultValue()
    let defaultAddress: IPv4Address = createDefaultValue()
}
```

Trying to do the above in Java would be a major pain. It would require passing in a `Class` object and using reflection
to call the no-arg constructor, which might not be there at runtime:

```java
public <T> T createDefaultValue(Class<T> clazz) throws ReflectiveOperationException {
    return clazz.getConstructor().newInstance();
}

public void createInstances() {
    try {
        // This would fail because Integer doesn't have a no-arg constructor.
        var defaultInt = createDefaultValue(Integer.class);
        // ArrayList does have a public no-arg constructor.
        var defaultArrayList = createDefaultValue(ArrayList.class);
        // This would fail because even though Inet4Address has a no-arg constructor, it is not public.
        var defaultAddress = createDefaultValue(Inet4Address.class);
    } catch (ReflectiveOperationException e) {
        e.printStackTrace();
    }
}
```

While it is advantageous that Swift allows protocols to specify required initializers, it can cause problems in
unexpected situations. This usually comes up when trying to use a protocol type for a generic when a concrete type is
required. For example, the following will not work:

```swift
let defaultValue: Default = createDefaultValue()
```

The compiler complains with the message, "Type 'any Default' cannot conform to 'Default'. Only concrete types such as
structs, enums and classes can conform to protocols." The problem here is that even though `Default` defines an
initializer, it is not known which type to create when the type is `any Default`. Should it create an `Int`, an `Array`,
or an `IPv4Address`? The compiler is not able to answer that question, so it raises an error. Luckily, the compiler
provides a link to
[further documentation](https://docs.swift.org/latest/documentation/diagnostics/protocol-type-non-conformance/) that
explains the issue.

I
[ran into this problem](https://github.com/joeseibel/sudoku-solver/blob/754f06f53b2f08dc8c0e16c906acd1cc5e7536ad/SudokuSolver_Swift/SudokuSolver_Swift/logic/extreme/GroupedXCycles.swift#L215-L248)
when I was implementing the logical solution Grouped X-Cycles in Swift. I had originally tried to have `Node` be a
protocol, but then I ran into this problem when trying to create a `WeightedUniqueElementsGraph<Node, Strength>`. The
problem is that a graph's node type must conform to `Decodable` which is a protocol that requires an initializer. This
is needed so that the entire graph type can also be decodable. Due to these requirements, I was not able to use a
protocol type as the graph's node type even though I wasn't going to use the functionality that `Decodable` provides. As
a result, I ended up turning `Node` into an enum instead of a protocol. This problem really confused me when I
encountered it and it took a while for me to figure out. It all makes sense when I take the time to think about it, but
it was very counterintuitive given my JVM experience.

#### Common Protocols

One of the design decisions that distinguishes Swift from Java is that Swift has protocols for certain common object
functionalities whereas Java simply added methods to the root type `Object`. In Java, every object has the methods
`equals()`, `hashCode()`, and `toString()`. While this is convenient, it does cause a couple problems. First, every Java
object has these methods even if it doesn't make sense to override them for a particular type. Secondly, it is a common
enough pitfall that a programmer might override `equals()`, but forget to override `hashCode()`, which can cause
performance problems when that type is used in a `HashMap` or a `HashSet`. I have personally fallen prey to this issue.

Instead of having a common root type with all of these methods, Swift chose to create the protocols `Equatable`,
`Hashable`, and `CustomStringConvertible` which allows types to opt-in to these functionalities when appropriate. This
means that a type cannot be compared with the double-equals operator (`==`) if that type does not conform to
`Equatable`. Likewise, only types that conform to `Hashable` can be used as keys in a `Dictionary`.

`CustomStringConvertible` is a little different from `Equatable` and `Hashable` because an object can be converted to a
`String` even it it doesn't conform to `CustomStringConvertible`. In that case, the result will be a default
developer-friendly representation of the object including the values of its stored properties. Using
`CustomStringConvertible` allows the programmer to create a more user-friendly representation.

I really like the decisions that Swift made here. I think it is better to opt-into these functionalities rather than
include them by default in all objects. Java should not change, because that would break everything, but I really like
Swift's decision here.

#### Tuples Cannot Conform to Protocols

One thing that I find very annoying is that tuples in Swift cannot conform to protocols. I've run into this issue twice
while implementing the Swift version of the solver.

The first place I ran into this issue was when implementing the `Board` type in Swift. I originally
[wanted to implement](https://github.com/joeseibel/sudoku-solver/blob/f7226e8b67954d4eddb739e13e80d7237ac67297/SudokuSolver_Swift/SudokuSolver_Swift/Board.swift#L65-L80)
an `enumerated()` method which would return a `Board<(Int, Int, Element)>`. The problem here is that the `Board` type
requires that the generic `Element` type conform to `Equatable`. To my surprise, tuples in Swift not only don't
automatically conform to `Equatable`, but they cannot be manually made to conform to `Equatable`. This is surprising
because the double-equals operator(`==`) can be used on tuples.

The second time I ran into this issue was when I was implementing graph-based logical solutions and
[wanted to use](https://github.com/joeseibel/sudoku-solver/blob/a1fa1ec14fcddb5cb742729ce2014be409be667e/SudokuSolver_Swift/SudokuSolver_Swift/Graphs.swift#L226-L246)
the tuple type `LocatedCandidate` as a vertex type in graphs. `Graph` requires any vertex type to conform to both
`Equatable` and `Codable`. Since `LocatedCandidate` is an alias for the tuple `(UnsolvedCell, SudokuNumber)`, it is not
possible to add protocol conformance to `LocatedCandidate`. I went with the normal workaround of creating a new struct
type instead of using a tuple.

It does seem that there is community interest in solving these issues; however, it is not clear when we will see a
change to the language. For more information, see the pitch
[User-defined tuple conformances](https://forums.swift.org/t/pitch-user-defined-tuple-conformances/67154).

### Extensions

Many modern programming languages have extension methods which allow a programmer to add methods to a type outside of
that type's declaration. I have encountered this feature before in Xtend, Kotlin, and Scala.
[Extensions](https://docs.swift.org/latest/documentation/the-swift-programming-language/extensions) in Swift take this a
step further and also allow a programmer to add protocol conformance to a type outside of that type's declaration. This
is a significant capability improvement over what I've encountered in Kotlin and Scala.

Let's first look at simply adding methods through extensions to existing types since this is a basic functionality of
extensions that are found in other languages as well. I'll be comparing extension methods in Kotlin with extensions in
Swift because they accomplish similar things with different syntax. The following example is the method `zipEveryPair()`
which is found in the file [Collections.swift](SudokuSolver_Swift/Collections.swift):

```swift
extension Collection {
    func zipEveryPair() -> [(Element, Element)] {
        combinations(ofCount: 2).map { pair in (pair[0], pair[1]) }
    }

    // Other methods have been omitted from this example.
}
```

Now, let's compare the above Swift example with the equivalent Kotlin example:

```kotlin
fun <T> List<T>.zipEveryPair(): List<Pair<T, T>> =
    flatMapIndexed { firstIndex, first -> drop(firstIndex + 1).map { second -> first to second } }
```

Swift extension methods are defined within an `extension` block for the extended type while Kotlin extension methods are
top-level functions with the name of the extended type prepended to the method name. I find Kotlin's approach to be a
little more concise, but Swift has good reason to have an `extension` block. Another difference is how generics are
handled. In Swift, I didn't have to define a new generic type. The associated type `Element` which is defined in
`Collection` is fully accessible for use within the extension. However, in Kotlin, I had to define the generic type `T`
and I could not use the generic type from the definition of `List`. This is a minor difference, but it does mean that
when adding an extension method to a generic type, the specification of generics can be a little more noisy in Kotlin
than Swift.

Another nice feature of extensions is that it is possible to add generic constraints which limit when an extension
applies to an extended type. For example, the solver has the extension method `mergeToRemoveCandidates()` which is used
to convert from an array of `LocatedCandidate` objects to an array of `BoardModification` objects. In this case, it only
makes sense for the extension method to be available on arrays of `LocatedCandidate` objects instead of all arrays in
general. Here is the extension declaration for `mergeToRemoveCandidates()` which can be found in the file
[BoardModification.swift](https://github.com/joeseibel/sudoku-solver/blob/cb2cf9854caeb5e2b421d36e2a07ce11f347c475/SudokuSolver_Swift/SudokuSolver_Swift/BoardModification.swift#L76-L87):

```swift
extension Sequence<LocatedCandidate> {
    func mergeToRemoveCandidates() -> [BoardModification] {
        // Method body omitted from example.
    }
}
```

In this example, the generic parameter `LocatedCandidate` is simply added to the generic type `Sequence` in the
extension declaration. Kotlin offers the same capability with slightly different syntax:

```kotlin
fun List<LocatedCandidate>.mergeToRemoveCandidates(): List<RemoveCandidates> = // Method body omitted from example.
```

The above examples are the simplest forms of generic constraints on extensions. They can get a lot more complicated.

This is where the similarities between extensions in Swift and Kotlin end. They both support adding methods and
properties to existing types as well as adding those members only when certain generic constraints are satisfied. Swift
takes extensions further and adds more capabilities. The first additional capability that I want to address is that
Swift allows extensions to contribute initializers to types as well. I take advantage of this capability in a few
places. One example is that I use an extension to allow a `Board<SudokuNumber>` to be created from a `String`. This
extension can be found in the file
[SudokuNumber.swift](https://github.com/joeseibel/sudoku-solver/blob/3d5ca693ac339fcb4ebefef4198502f685a8818b/SudokuSolver_Swift/SudokuSolver_Swift/SudokuNumber.swift#L46-L51):

```swift
extension Board<SudokuNumber> {
    init(board: String) {
        precondition(board.count == unitSizeSquared, "board.count is \(board.count), must be \(unitSizeSquared).")
        self.init(elements: board.chunks(ofCount: unitSize).map { row in row.map { SudokuNumber(number: $0) } })
    }
}
```

Kotlin does not have the ability to add a constructor to an existing type through an extension. In Kotlin, I instead use
a
[top-level function](https://github.com/joeseibel/sudoku-solver/blob/3d5ca693ac339fcb4ebefef4198502f685a8818b/SudokuSolver_Kotlin/src/main/sudokusolver/kotlin/SudokuNumber.kt#L34-L37):

```kotlin
fun parseBoard(board: String): Board<SudokuNumber> {
    require(board.length == UNIT_SIZE_SQUARED) { "board.length is ${board.length}, must be $UNIT_SIZE_SQUARED." }
    return Board(board.chunked(UNIT_SIZE) { row -> row.map { sudokuNumber(it) } })
}
```

The last capability that I want to talk about is that extensions in Swift allow a programmer to
[add protocol conformance](https://docs.swift.org/latest/documentation/the-swift-programming-language/protocols#Adding-Protocol-Conformance-with-an-Extension)
to an existing type, even if that type was defined in a library that the programmer doesn't control. For example, the
following demonstrates adding custom protocol conformance to a couple standard library types:

```swift
protocol Countable {
    var count: Int { get }
}

extension Range<Int>: Countable {
    var count: Int {
        upperBound - lowerBound
    }
}

extension String: Countable {
    // String already has a count property which satisfies the requirements for Countable.
}
```

Other languages like Kotlin do not offer this functionality. Often times in those languages, programmers will resort to
defining custom wrapper types.

While it is still legal to add protocol conformance to a type's declaration, I have decided to only add protocol
conformance through extensions even for types that I control. I did this for stylistic reasons so that all of the
methods and properties needed for protocol conformance would be grouped together. This makes it easier to see which
methods are associated with which protocols. For example, the following is an extension in which I made `SudokuNumber`
conform to `Comparable`. This can be found in the file
[SudokuNumber.swift](https://github.com/joeseibel/sudoku-solver/blob/3d5ca693ac339fcb4ebefef4198502f685a8818b/SudokuSolver_Swift/SudokuSolver_Swift/SudokuNumber.swift#L28-L32):

```swift
extension SudokuNumber: Comparable {
    static func < (lhs: SudokuNumber, rhs: SudokuNumber) -> Bool {
        lhs.rawValue < rhs.rawValue
    }
}
```

Even though adding protocol conformance to a type using an extension is an excellent and wonderful feature, there can be
some problems that arise. What if a programmer wants to add protocol conformance to a type and both the type and the
protocol are imported? If that is the only extension adding that protocol's conformance to that type in the whole
binary, then everything works out well. However, what if multiple libraries each contribute their own extensions for the
same protocol and the same type? Which extension wins in the final binary? This is ambiguous and Swift doesn't have a
clear answer to which implementation wins, or even which implementation **should** win. Luckily, the compiler will issue
a warning in the event of potential problems.

I actually ran into this when implementing the solver. I wanted to add `Hashable` conformance to the type
`WeightedGraph`, but both the protocol and type are imported. `Hashable` is a part of Swift's standard library and
`WeightedGraph` comes from the `SwiftGraph` module. When I first wrote my extension, the compiler warned of potential
problems if the owners of `SwiftGraph` were to ever add their own conformance of `Hashable` to `WeightedGraph`. The
solution was to add the `@retroactive` attribute to my extension which essentially says to the compiler, "I understand
the risks of potential problems here. Please compile anyway and don't warn me about it." Here is the final version of my
extension which can be found in the file
[Graphs.swift](https://github.com/joeseibel/sudoku-solver/blob/a1fa1ec14fcddb5cb742729ce2014be409be667e/SudokuSolver_Swift/SudokuSolver_Swift/Graphs.swift#L103-L116):

```swift
/*
 * To understand why the retroactive annotation is used, see this Swift proposal:
 * https://github.com/swiftlang/swift-evolution/blob/main/proposals/0364-retroactive-conformance-warning.md
 *
 * If SwiftGraph ever adds its own conformance of WeightedEdge to Hashable, then this extension should be removed.
 */
extension WeightedEdge: @retroactive Hashable where W: Hashable {
    public func hash(into hasher: inout Hasher) {
        hasher.combine(u)
        hasher.combine(v)
        hasher.combine(directed)
        hasher.combine(weight)
    }
}
```

Just like how Swift has the ability to add protocol conformance to a type outside of its declaration, Rust also has the
ability to have a type implement a trait outside of the type's declaration. However, Rust does not have the same
ambiguity problems that Swift does. When implementing a trait for a type in Rust, either the trait, the type, or both of
them must be defined in the local crate and not imported from a library. It is not possible to implement a trait for a
type when both the trait and the type are defined outside of the crate. For example, the following Rust code will not
compile since both the trait `Default` and the struct `Ipv4Address` come from the standard library:

```rust
// error[E0117]: only traits defined in the current crate can be implemented for types defined outside of the crate
impl Default for Ipv4Addr {
    fn default() -> Self {
        Ipv4Addr::LOCALHOST
    }
}
```

Overall, I find that extensions in Swift are really nice. It is very advantageous to be able to add protocol conformance
to existing types. I wish this kind of feature would be available in languages such as Kotlin, but I'm sure that there
would be challenges getting it to work with the JVM.

### Error Handling

I have personally found
[error handling](https://docs.swift.org/latest/documentation/the-swift-programming-language/errorhandling) in Swift to
be a bit strange. Swift errors feel like they are at a halfway point between checked exceptions and unchecked
exceptions. This might be one of the few Swift features that I'm not the biggest fan of.

Coming from a Java background, I am very familiar with checked exceptions and I like them. It makes sense to me that
functions should declare which errors they can cause so that the compiler can check that expected errors are handled.
Yes I know that abuses can occur and that programmers have found all kinds of lazy ways of ignoring checked exceptions,
but I still like the principal of them. The more that the compiler can check, the better.

I know that many languages have rejected checked exceptions, even some JVM languages such as Kotlin and Scala. I think
this is a mistake. It requires library writers to explicitly document all possible exceptions and it requires library
users to ensure themselves that they are handling all possible exceptions, all without compiler support. This makes no
sense to me. It feels like unchecked exceptions are embracing dynamic typing for possible errors even if the language
embraces static typing generally. I understand unchecked exceptions in languages like Python that have a strong history
of dynamic typing, but I don't understanding it in languages like C# that have strong and static typing.

Swift occupies a middle ground in which functions that can throw errors must be declared with the `throws` keyword, but
they don't have to list the errors that they can throw. In this way, the Swift compiler gives some support to ensure
that the possibility of errors are handled, but programmers are still left to depend upon documentation to figure out
which errors should be handled. I know that Swift has introduced typed throws, but this is optional and not the default
or preferred way of handling errors.

I will admit that Swift's halfway-checked errors do address a common problem with Java's checked exceptions. Java 8's
stream operations do not play well with checked exceptions. For example, let's consider a case in which we want to
convert a list of filenames into a list of contents of each file using a functional programming approach. A naive
attempt might result in this:

```java
try {
    var contents = filenames.stream().map(filename -> Files.readString(Path.of(filename))).toList();
    IO.println("Success");
} catch (IOException e) {
    IO.println("IOException: " + e.getMessage());
}
```

This won't compile and it will fail with the following error message:

```txt
Unhandled exception: java.io.IOException
```

This can be a little confusing because there is a try-catch in the above example and it even handles `IOException`. The
problem is that the call to `Stream.map()` expects a functional argument that doesn't declare the ability to throw an
`IOException`. To be more specific, the `map()` method takes a `Function` as an argument and `Function`'s `apply()`
method doesn't have a `throws` clause. Therefore, the lambda passed to `map()` cannot throw any checked exception. In
Java, this can be addressed by wrapping any checked exceptions in an unchecked exception type and then throwing that
unchecked exception:

```java
try {
    var contents = filenames.stream().map(filename -> {
        try {
            return Files.readString(Path.of(filename));
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }).toList();
    IO.println("Success");
} catch (RuntimeException e) {
    if (e.getCause() instanceof IOException ioException) {
        IO.println("IOException: " + ioException.getMessage());
    }
}
```

This is really, really, really ugly. It also circumvents Java's checked exceptions thus preventing the compiler from
ensuring that the `IOException` is properly handled. Swift's halfway-checked errors interact better with a functional
style of programming. Here is the same example rewritten in Swift:

```swift
do {
    let contents = try filenames.map { try String(contentsOfFile: $0, encoding: .utf8) }
    print("Success")
} catch {
    print("Error: \(error.localizedDescription)")
}
```

This looks a lot better. The call to `String.init(contentsOfFile:encoding:)` can throw an error and that is propagated
up and eventually thrown out of the call to `map(_:)`. This is because `map(_:)` takes a functional argument that is
declared as `throws`. One interesting thing is that `map(_:)` is written in way so that it will only throw an error if
the argument passed to it also throws an error. The compiler is able to figure this out and will require error handling
for the call to `map(_:)` if it's argument throws an error, but it does not require error handling for arguments to
`map(_:)` that don't throw errors. The mechanism that gives `map(_:)` this flexibility has actually changed with the
addition of typed throws in Swift 6. Before Swift 6, `map(_:)` was declared with the
[`rethrows` keyword](https://docs.swift.org/latest/documentation/the-swift-programming-language/declarations#Rethrowing-Functions-and-Methods),
which indicates that a function will only throw an error if any of its functional arguments throw an error. This is what
the signature for `map(_:)` looked like before Swift 6:

```swift
public func map<T>(_ transform: (Element) throws -> T) rethrows -> [T]
```

Since the addition of typed throws, `map(_:)` has been modified to preserve specific error types through the use of a
generic parameter:

```swift
public func map<T, E>(_ transform: (Element) throws(E) -> T) throws(E) -> [T]
```

For untyped throws, both versions work exactly the same way. The reason that the second version is able to properly
handle cases that don't throw any errors is that when a function doesn't throw any errors, that can also be expressed as
`throws(Never)`. When passing a functional argument that doesn't throw any errors, the generic parameter `E` will be
inferred to be `Never` and then the compiler will know that the call to `map(_:)` cannot throw any errors itself.

I do want to revisit the issue of relying on documentation with untyped throws in Swift. The call to
`String.init(contentsOfFile:encoding:)` is actually a frustratingly interesting case because the official documentation
doesn't even state anything about what kinds of errors can be thrown. From a library API and documentation perspective,
it seems like this initializer is saying, "I can fail, but please don't worry about how I can fail." There is no
officially supported way of distinguishing between the different kinds of errors that can occur here. It turns out that
[I'm not the only one](https://forums.swift.org/t/the-officially-recommended-way-to-read-from-a-file/83485) who has
noticed this lack of documentation for specific errors here.

Overall, I do think that Swift's approach to error handling is better than unchecked exceptions. In Swift, the
operations that can fail are still marked and the compiler requires that the possibility of an error must still be
handled. However, I still like checked exceptions better. I could almost love Swift's typed throws, especially with how
it solves the problem of using exceptions in functional operations, but Swift sees typed throws for limited use cases
and not for general error handling.

After looking at these various forms of error handling, I think my preference is for Rust's `Result` type. This gets all
of the enforcements of checked exceptions while being a basic part of the type system. `Result`s also play nicely with
functional operations. Here is how the file reading example looks in Rust:

```rust
let contents: io::Result<Vec<_>> = filenames.map(fs::read_to_string).collect();
match contents {
    Ok(_) => println!("Success"),
    Err(e) => println!("Error: {}", e),
}
```

This above example also demonstrates Rust's ability to convert from a list of `Result`s to a `Result` of a list. Unless
if I find a very compelling argument or another significant advancement, I think that Rust's `Result` type will continue
to be my favorite form of error handling.
