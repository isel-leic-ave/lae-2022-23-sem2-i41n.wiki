**Lessons:**
* _01-03-2023_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#aula-01)
* _03-03-2023_ - [Lesson 02 - Java Type System, Components and Metadata](#aula-02)
* _08-03-2023_ - [Lesson 03 - Kotlin to JVM](#aula-03)
* _08-03-2023_ - [Lesson 04 - Unmanaged versus Managed](#aula-04)
* _10-03-2023_ - [Lesson 05 - Programming with Metadata](#aula-05)
* _15-03-2023_ - [Lesson 06 - Programming with Metadata](#aula-06)
* _15-03-2023_ - [Lesson 07 - Logger via reflection](#aula-07)
* _17-03-2023_ - [Lesson 08 -  Logger and interface Getter and Annotations](#aula-08)
* _22-03-2023_ - Lesson 09 - Lab 1 - Assignment 1
* _22-03-2023_ - Lesson 10 - Lab 2 - Assignment 1
* _24-03-2023_ - [Lesson 11 - Logger and Annotations with Class parameter](#aula-11)
* _27-03-2023_ - Lesson 12 - Lab 3 - Assignment 1
* _27-03-2023_ - Lesson 13 - Lab 4 - Assignment 1
* _05-04-2023_ - [Lesson 14 -  Reflection Exercises](#aula-14)
* _12-04-2023_ - [Lesson 14 -  Bytecode](#aula-14b)
* _12-04-2023_ - [Lesson 15 - Benchmarking](#aula-15)
* _14-04-2023_ - [Lesson 16 -  Meta-programming and Cojen Maker](#aula-16)
* _19-04-2023_ - [Lesson 17 - LoggerDynamic](#aula-17)
* _19-04-2023_ - [Lesson 18 - Benchmarking](#aula-18)
* _21-04-2023_ - Lesson 19 - Lab 5 - Assignment 2
* _26-04-2023_ - Lesson 20 - Lab 6 - Assignment 2
* _26-04-2023_ - Lesson 21 - Lab 7 - Assignment 2
* _28-04-2023_ - [Lesson 22 - Boxing Unboxing](#aula-22)
* _26-04-2023_ - Lesson 23 - Lab 8 - Assignment 2
* _26-04-2023_ - Lesson 24 - Lab 9 - Assignment 2
* _05-05-2023_ - [Lesson 25 - Garbage Collector](#aula-25)
* _10-05-2023_ - [Lesson 26 - Sequences](#aula-26)
* _10-05-2023_ - [Lesson 27 - yield](#aula-27)
* _12-05-2023_ - [Lesson 28 - Closeable](#aula-28)
* _17-05-2023_ - [Lesson 29 - Exercises with lazy sequences](#aula-29)
* _17-05-2023_ - [Lesson 30 - Generics and Type Erasure](#aula-30)
* _19-05-2023_ - Lesson 31 - Lab 10 - Assignment 3


---

**Bibliography** - 
[The Well-Grounded Java Developer, Second Edition](https://www.manning.com/books/the-well-grounded-java-developer-second-edition):
* 1.1 - The language and the platform
* 1.2 - The new Java release model
* 9,6 - Java interoperability
* 4.1 - Class loading and class objects
* 4.2 - Class loaders
* 4.3 - Examining class files
* 4.5 - Reflection
***
* 4.5 - Bytecode
* 7.1 - Performance terminology: Some basic definitions
* 7.2 - A pragmatic approach to performance analysis
* 7.3 - What went wrong? Why do we have to care?
* 7.4 - Why is Java performance tuning hard?
* 7.5 - Garbage collection
***
* 15.3.7 - Sequences
* 16.3 - Under the hood with Kotlin coroutines

## <a name="aula-01">Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node</a>

* Bibliography and Lecturing methodology: github and slack.
* Tools: `javac`, `javap`, `kotlinc`, JDK 17 and gradle.
* Program outline in 3 parts:
  1. Java Type System and Reflection;
  2. Metaprogramming and Performance;
  3. Iterators versus Sequences (`yield`). Generics and Reified type parameters.
* [Project](https://github.com/isel-leic-ave/autorouter) in 3 parts according to program outline.
***
* Managed Runtime or Execution Environment.
* Informally _virtual machine_ (VM) or _runtime_
* Historic evolution since Java to nowadays
* Examples of languages targeting JVM: Java, kotlin, Scala, Clojure.
* Examples of languages targeting Node: JavaScript, TypeScript, Kotlin.
* Java syntax similar to C and C++.
* Distinguish between Programming Language `<versus>` VM

## <a name="aula-02">Lesson 02 - Java Type System, Components and Metadata</a>

* **Type System** - Set of rules and principles that specify how types are defined and behave.
* Module `.class`for each `class` definition
* [CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
  * e.g. `-cp .` - local folder
  * e.g. `-cp .:JetBrains/IntelliJIdea2022.2/plugins/Kotlin/lib/*` 
  * (for windows use `;` rather than `:`)
* Class have **Members**
* **Members** may be: _Fields_, _Constructors_ or _Methods_.
* Constructor is a function with name `"<init>"` returning `void`.
* Using `javap -p Student.class` to inspect metadata
* Using `javap -c -p AppKt.class` to inspect metadata and bytecode definition of data class `Point`
* Analyzing kotin properties in Java.
* **There are NO properties in Java Type System**.
* A Kotlin property may generate: 
  * Backing field -- accessed with `getfield` bytecode.
  * Getter, i.e. function `get...` -- called with `invoke...` bytecode.
  * Setter, i.e. function `set...` (if defined with `var`).
* Kotlin `val` `<=>` Java `final`.
* **FIELDS** => MEM
* bytecode `invokevirtual` to call e.g. `getNr()` and `print()`
***
* **Component** - Reusable software unit, with:
  * IR - code in _intermediate representation_ (e.g. bytecode, IL, other)
  * Metadata - auto description
  * Ready to use `=>` does not require static compilation.
  * API `=>` conforms to a public interface.
  * Indivisible `=>` 1 module (file)
* **Software development by Components**:
  * Reduce Complexity;
  * Promote Reuse.
* Developer roles:
  * Provider - provides a component with a well-known API (e.g. `Point`)
  * Client - uses the component from a provider to build an Application, or another component (e.g. `App`).
* Managed Runtime:
  * Software components = Metadata + IR (_intermediate representation_) (e.g. bytecode)
  * Interoperability supported at bytecode and metadata level e.g. Java <> Kotlin 
  * Portability - Compile once and run everywhere with VM, e.g. JRE.
  * Jitter - Just-in-time compiler
  * Safety - NO invalid memory accesses
  * GC - Garbage Collector.
  * ClassLoader and CLASSPATH - dynamic and lazy load.

## <a name="aula-03">Lesson 03 -  Kotlin to JVM</a>

* Homework 01 resolution
* [Java Type descriptors](https://docs.oracle.com/javase/specs/jvms/se10/html/jvms-4.html#jvms-4.3.2)
* [Java access control](https://docs.oracle.com/javase/tutorial/java/javaOO/accesscontrol.html)
* Immutability through `final` fields equivalent to kotlin `val`
* [Virtual](https://en.wikipedia.org/wiki/Virtual_function) and _non-virtual_ methods (Kotlin `open` _versus_ Java `final` )
* Optional `@Override` annotation in Java equivalent to kotlin keyword `override`
* Java `static` members
* Translating kotlin companion objects to Java
* Translating kotlin extensions to Java

## <a name="aula-04">Lesson 04 -  Managed _versus_ Unmanaged</a>

* **Unmanaged** `<versus>` **Managed**
* Static `<versus>` Dynamic link
***
* Building **unmanaged** components with static link:
    * NOT a unit, but two parts instead: _header_ + _obj_
    * Need of a header file that describes the component content
    * Different _builds_ for different architectures
    * **Structural** modifications (new _header_) `=>` compilation + link
    * **Behavioral** modifications `=>` link
* Demo with an **unmanaged** `App` using a `Point`.
  * _Static compilation_ (`gcc -c`) and _static link_ (`gcc`)
* Demo with a **managed** `App` using a `Point`.
  * **Jitter** (just-in-time compiler) - compiles IR to native code (e.g. x86, amd64, ppc) at runtime
  * **Dynamic link** - `Point.class` on `App` compilation + link at runtime.
  * **Lazy Load** - `Point.class` is loaded only when needed 

## <a name="aula-05">Lesson 05 -  Programming with Metadata</a>

* Homework 02 resolution
* Translating kotlin companion objects to Java
* Java static _nested classes_ e.g. `class Person { static class Companion { .. }}` => `Person$Companion`
* Java static constructor
* Singleton design pattern
* Private instance constructor to avoid new objects.
* Translating kotlin extensions to Java.
***
* **Reflection**  _object oriented_ API for _metadata_
***
* `KClass` is representing a type in Kotlin, whereas `Class` is representing a type in JVM.
* `KClass` `--- .java --->` `Class`
* `Class` `---- .kotlin --->` `KClass`
* `TypeName.class` - returns the `Class` corresponding to the type `TypeName`.
* `refObject.getClass()` - returns the `Class` of the object referenced by `refObject`.
***
* Java Reflection API (`java.lang.reflect`): `Class`, `Member`, `Field`, `Executable`, `Constructor`, `Method` and `Parameter`.
* Inspecting functions trough Reflection API
* `Method` => `Class<?> getReturnType()`; `Parameter[] getParameters()`;
* `Parameter` => `Class<?> getType()` - the declared type for the parameter represented by this `Parameter`.
* `Field` => `Class<?> getType()` - the declared type for the field represented by this `Field`.
* **NOTICE** do not mislead `getType()` with `getClass()`
***
* Invoking methods and creating instances:
* `Method` => `Object invoke(Object obj, Object... args)` 
  * Invokes the underlying method represented by this `Method` object,
  on the specified object `obj` with the specified parameters `args`.
* **Check if a method is static** - `Modifier.isStatic(m.getModifiers())`
* `Constructor` => `T newInstance(Object... initargs)`
  * Uses the constructor represented by this `Constructor` object to create and initialize
  a new instance of the constructor's declaring class, with the specified parameters `initargs`.
***
* `ClassLoader` - class-loading capability exposed to the user programmer.
  * `BootstrapClassLoader` - used to get the absolute basic system loaded—essentially `java.base`.
  * `AppClassLoader` - loads the application classes in CLASSPATH.
  * `UrlClassLoader` - loads classes and resources from a search path of URLs.
* Example
```java
static Stream<Class<?>>listClassesInClasspath() throws IOException {
    ClassLoader cl = ClassLoader.getSystemClassLoader();     // An AppClassLoader instance
    return list(cl.getResources("")).stream()
            .filter(url -> url.getProtocol().equals("file")) // Exclude jar files
            .map(url -> new File(toURI(url)))
            .flatMap(f -> f.isDirectory() ? stream(f.listFiles()) : Stream.of(f))
            .filter(f -> f.getName().contains(".class"))
            .map(f -> loadClass(cl, qualifiedName(f.getName())));
}
```

## <a name="aula-06">Lesson 06 - Programming with Metadata</a>

* Homework 03 resolution
***
* Distinguishing between streams of `java.io` and `java.util.stream`.
* `java.io` streams are related with implementations of `InputStream` and `OutputStream`.
* `java.util.stream` provides abstractions on sequences and its operations like `filter`, `map`, `reduce`, etc.
***
* Type check, e.g. if `m` is compatible with `Method`: 
  * `m instanceof Method` => `true` if `m` is an instance of the class `Method` or any inherited class.
  * `m.getClass() == Method` => `true` if `m` has exactly the type `Method`.
* `get<member>` _versus_ `getDeclared<member>` to get inaccessible members (e.g. `private`).
* `setAccessible(boolean)` => to invoke inaccessible methods or constructors (e.g. `private`)

## <a name="aula-07">Lesson 07 - Logger via reflection</a>

* Distinguishing the role of `App` _domain_ `--->` `Logger` _utility_.
* Unit tests with sample domain `Student` and `Point`
* Simple `Logger` `--->` `Printer`
* Decouple `Logger` _output_ into a `Printer` interface.
* Implement `PrinterConsole` and `PrinterBuffer`.
* Make `PrinterConsole` singleton.
* `logFields(Object target)`
* `logProperties(Object target)` - for parameterless methods with `get` prefix and non void return type.
***
<a href="https://yuml.me/edit/7d21ae3a"><img src="http://yuml.me/7d21ae3a.svg"></a>


## <a name="aula-08">Lesson 08 -  Logger and interface Getter and Annotations</a>

* Maintain _getters_ on `Map<Class<?>, List<Getter>>`
* `interface Getter { void getAndPrint(target: Object) }`
* Distinct implementations: `loadFieldGetters()`, `loadPropertyGetters()`, ...
* [Annotations](https://docs.oracle.com/javase/tutorial/java/annotations/)
* `isAnnotationPresent(Class<? extends Annotation> annotationClass)`
* `getAnnotation(Class<T> annotationClass)`
* [`Retention`](https://docs.oracle.com/javase/specs/jls/se18/html/jls-9.html#jls-9.6.4.2)
* `@NonLog` and `AltName(name="<alternate name>"`


## <a name="aula-11">Lesson 11 - Logger and Annotations with Class parameter</a>

* Customizing the value printed by Logger. 
* How to pass a function to annotations?
* Use `Class` as annotation parameter.


## <a name="aula-14">Lesson 14 -  Reflection Exercises</a>

1. Develop the utility Java function `Comparator<Object> comparerOrder(Class<?> klass)` that
   returns an instance of [`Comparator`](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)
   that is able to compare objects of the type represented by `klass`, according
   to the properties which are **both**: `Comparable` and annotated with
   `Comparison`.
   Notice that you should compare respecting the order specified in annotation.
   Example:

<table>
<tr>
<td>

```kotlin
class Student (
  @Comparison(2) val nr:Int,
  val name: String,
  @Comparison(1) val nationality: String,
)
```

</td>
<td>

```kotlin
val s1 = Student(12000, "Ana", "pt")
val s2 = Student(14000, "Ana", "pt")
val s3 = Student(11000, "Ana", "en")
val cmp = comparerOrder(Student::class)
assertTrue { cmp.compare(s1, s2) < 0 } // same nationality and 12000 is < 14000
assertTrue { cmp.compare(s2, s3) > 0 } // “pt” is > “en”
```

</td>
</tr>
</table>

2. Develop the utility Java function `Comparator<Object> comparer(Class<?> klass)` that returns a new intance of
   [`Comparator`](https://docs.oracle.com/javase/8/docs/api/java/util/Comparator.html)
   and it is able to compare instances of type represented by `klass`, according
   to the properties which are: `Comparable` **OR** annotated with
   a `Comparison` that specifies a `Comparator` for that property,
   according to the following example:
   
<table>
<tr>
<td>

```kotlin
class Person(
  val id: Int,
  val name: String,
  @Comparison(cmp = AddressByRoad::class) val address: Address,
  @Comparison(cmp = AccountByBalance::class) val account: Account) {
}

class AccountByBalance : Comparator<Account>{
  override fun compare(o1: Account, o2: Account): Int {
    return o1.balance.compareTo(o2.balance);
  }
}

class AddressByRoad : Comparator<Address> {
  override fun compare(o1: Address, o2: Address): Int {
    return o1.road.compareTo(o2.road)
  }
}
```

</td>
<td>

```kotlin
val p1 = Person(11000, "Ana", Address("Rua Amarela", 24), Account("FD3R", 9900))
val p2 = Person(11000, "Ana", Address("Rua Rosa", 24), Account("8YH5", 9900))
val p3 = Person(11000, "Ana", Address("Rua Rosa", 24), Account("JK2E", 100))
val p4 = Person(11000, "Ana", Address("Rua Rosa", 97), Account("BFR5", 100))
val p5 = Person(17000, "Ana", Address("Rua Rosa", 97), Account("BFR5", 100))
val cmp = Comparer<Person>(Person::class)

assertTrue { cmp.compare(p1, p2) < 0 } // Rua Amarela is < Rua Rosa
assertTrue { cmp.compare(p2, p3) > 0 } // 9900 is > 100
assertEquals(0, cmp.compare(p3, p4))   // All properties are equal
assertTrue { cmp.compare(p4, p5) < 0 } // 11000 is < 17000
```

</td>
</tr>
</table>

## <a name="aula-14b">Lesson 14 -  Bytecode</a>

* **Reference Types** are _instantiated_ in bytecode with:
  * `new` - _Allocates_ storage on Heap, initializes space and the object's header, and returns the reference to newbie object.
  * `invokespecial` - Call to class `<init>` method (corresponding to constructor).
* Instantiating a refence type, e.g. `Student(765134, "Ze Manel")` may produce in bytecode:
```
new           #8   // class Student
dup                // duplicates the value on top of the stack
...                // One load (push) for each parameter of <init> (constructor)
invokespecial #14  // Method Student."<init>"
```
* `invokestatic` - no `this`required
* `invokespecial` - static dispatch (i.e. non polymorphic)
* `invokevirtual` - dynamic dispatch (i.e. polymorphic)
* `invokeinterface` - dynamic dispatch (i.e. polymorphic) for interface methods
* Constant Pool
* 16-bit index into the constant pool
* Load and store opcodes
* Shortcut opcode forms
* Arithmetic
* Execution Flow

## <a name="aula-15">Lesson 15 - Benchmarking</a>

* Benchmark - assess the relative performance
* Benchmark **!=** Unit Tests
* A naif approach - direct measurement, e.g.
  * `measureTimeMillis {  logger.log(Student(...)) }.also { println("logger.log() took $it millis"); }`
* Some Problems: 
  1. Mixing domain instantiation (i.e. `Student`) with operation execution `logger.log()`.
  1. First execution includes Jitter overhead and misses optimizations.
  1. Milliseconds could not be accurate  enough.
  1. IO may be orders of magnitude slower than `log` operation itself
  1. IDE (e.g. InteliJ) may induce other overheads.
  1. Absolute results in milliseconds may vary on different hardware environments. 
  1. `System.currentTimeMillis()` includes a System call with implicit overhead.
  1. Garbage Collector may degrade performance  
* Minimize side effects: 
  1. Remove domain instantiation from operation measurement 
  1. Include warm-up => Optimizations may improve performance 
  1. Measure the total execution of several iterations rather than several measurements of single executions.
  1. Avoid IO => Mocking IO 
  1. Avoid extra tools such as IDE (e.g. InteliJ), gradle, or other => run directly on VM (e.g. `java`)
  1. Baseline => How much can we improve performance?
  1. _same as 3._
  1. GC => Run several iterations and discard most divergent results.
* JMH - Java Microbenchmark Harness.
* Benchmark tests annotated with `@Benchmark`.
* [JMH Gradle Plugin](https://github.com/melix/jmh-gradle-plugin)
* `gradlew jmhJar`
* `java -jar <path to JAR> -f 1 -wi 4 -i 4 -w 2 -r 2 -tu ms`:
  * `-f` - forks
  * `-wi` - warm-up iterations
  * `-i` - iterations
  * `-w` - each warm-up iteration duration
  * `-r` - each iteration duration
  * `-tu` - time unit


## <a name="aula-16">Lesson 16 -  Meta-programming and Cojen Maker</a>

* Introduction to Metaprograming and dynamic code generation;
* Cojen Maker API: `ClassMaker`, `MethodMaker`, `FieldMaker`
* `finish(): Class`, `finishTo(OutputStream)`
* Auxiliary function `printBytecodes(bytes: ByteArray)` of `autorouter` test project.


<a href="isel-LAE-2023-week6-meta-programming.pdf"><img src="isel-LAE-2023-week6-meta-programming.gif" width="300"></a>

## <a name="aula-17">Lesson 17 - LoggerDynamic with Cojen Maker</a>

* `Logger` refactoring with a base type `AbstractLogger` extended by every logger approach: _baseline_, _reflect_ or _dynamic_.
* Implementing a dynamic builder for a logger using Cojen Maker:
  * `ClassMaker buildLoggerDynamicForProperties(Class<?> domain)`

## <a name="aula-18">Lesson 18 - Benchmarking</a>

* Saving from the dead-code elimination.
* JMH `Blackhole` -  _"consumes" the values, conceiving **no** information to JIT whether the value is actually used afterwards._ 
* JMH API: `@Setup`, `@Param`, `@State`
* Comparing performance between: _baseline_, _reflect_ or _dynamic_.

## <a name="aula-22">Lesson 22 - Boxing Unboxing</a>

* _Casting_ between reference types: 
  * upcasting in bytecodes it is only copying references, e.g. `aload_0` and `astore_1`
  * downcasting includes `checkcast` bytecode
* `checkcast` checks for compatibility (i.e. same type or subtype).
* `checkcast` throws `ClassCastException` on unsuccess, otherwise leaves the object's
reference on top of the stack.
***
* Primitive `<->` Reference: _boxing_ or _unboxing_:
  * There is no specific JVM bytecode for these conversions.
  * Supported in JVM through auxiliary functions (i.e. `valueOf()` and `<type>Value()`)
    of _Wrapper_ classes.
* Primitive Type `->` Reference: _boxing_ through `<Wrapper Type>.valueOf(primitive)`
  * e.g. `fun boxing(nr: Int) : Any { return nr }`
* Reference Type `->` Primitive: _unboxing_ through `<Wrapper>.<primitive>Value()`
  * e.g. `fun unboxing(nr: Int?) : Int { return nr ?: throw Exception("Null not supported for primitive Int!") }`

|Types|Java|Kotlin|
|----|----|---|
|Value|`int`, `long`, `double`, ...| `Int`, `Long`, `Double`, ...|
|Reference|`Integer`, `Long`, `Double`, ...| `Int?`, `Long?`, `Double?`, ...|

## <a name="aula-25">Lesson 25 - Garbage Collector</a>

* Local values in Stack `<versus>` Objects in Heap.
* Local variables managed on stack \<_versus_\> Objects managed on Heap by _Garbage Collector_
  * _Stack frame_ on function's execution => cleaned on function completion, including local variables.
  * Unreachable objects are candidates for _Garbage Collector_
* Object's **layout** and _header_ (containing type information):
  * _header_ is useful for operations such as `obj::class` (`<=>` `obj.getClass()` in Java)
* [_Garbage Collection_](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t2) - "_process of looking at **heap memory**, identifying which objects are **in use** and which are not, and deleting the **unused** objects._"
* Unused object, or _unreferenced_ object.
* In use object, or a _referenced_ object:
  * "_some part of your program still maintains a pointer to that object._"
  * Referenced by a _root_ or belongs to a graph with a _root_ reference.
  * _root reference_: 
    * _Local_ variables - stored in the stack of a thread.
    * _Static_ variables - belong to  the class type stored in _permanent_ generation.
* GC basic process: 1. _Marking_ and 2. _Deletion_.
* _Deletion_ approaches:
  * Normal Deletion => holds a list to free spaces. !! memory allocation slower !!
  *  Deletion with _Compacting_ => move referenced objects together ++ makes new memory allocation faster !!! longer garbage collection time !!!
* _Generational Garbage Collection_:
  * Most objects are short lived => GC is more effective in younger generations.
  * Enhance the performance
* [JVM Generations](https://www.oracle.com/webfolder/technetwork/tutorials/obe/java/gc01/index.html#t3):
  * _Young Generation_ is where all new objects are allocated and aged.
  * _Old Generation_ is used to store long surviving objects.
  * _Permanent generation_ contains metadata, classes and methods.
* "_Stop the World_" events:
  * _minor garbage collection_ - collects the _young generation_.
  * _major garbage collection_ - collects the _old generation_.
* _Young Generation_ process: Eden, Survivor Space 0 and Survivor Space 1.

## <a name="aula-26">Lesson 26 - Sequences</a>

* Distinguishing between: 
  * General-purpose language, e.g. Kotlin, Java C#,
  * Domain-specific languages, e.g. SQL, Jetpack Compose, Linq, 
* E.g. SQL for relational data, e.g. `SELECT COUNT (DISTINCT ...) FROM ... WHERE ...`
* E.g. Jetpack Compose `application { Window { MaterialTheme { ... } Column {... } } }`
* E.g. Linq `from s in studentList group s by s.StandardID into sg select new { sg.Key, sg };`
* [**Collection Pipeline**](https://martinfowler.com/articles/collection-pipeline/) -
  "_organize some computation as a sequence of operations which compose by taking
  a collection as output of one operation and feeding it into the next._"
  * e.g. **method chaining**: `students.filter(...).map(...).distinct(...).count()`
  * e.g. **nested function**: `count(distinct( map (... filter (...))))`
* Collection pipeline: 
  * `Data Source` `-->` `Intermediate Operation*` `-->` `Terminal Operation`
  * May have many _intermediate operations_.
  * After the _terminal operation_ we cannot chain any  intermediate operation.
***
* **Query Example**: `From a students listing select the first surname starting with letter A of a student with number greater than 47000`.
* Divide and reorder requirements:
  * `From a students listing...` - _data source_
  * `... of a student with number greater than 47000` - - _intermediate operation_
  * `... surname ...` - _intermediate operation_
  * `... starting with letter A... ` - - _intermediate operation_
  * `... select the first...` - _terminal operation_
***
* Kotlin 2 distinct APIs for _collections pipeline_: Iterable _versus_ Sequences
* Collections are _eager_ with horizontal processing
* Sequences are _lazy_ with vertical processing and can be infinite.
* Marble diagrams.
* Implementing `convert` and `where` equivalent to the **eager** version of `map` and `filter`.

## <a name="aula-27">Lesson 27 - yield</a>

* Implementing `convert` and `where` equivalent to the **lazy** version of `map` and `filter`.
* Implementing lazy iterators `SequenceConvert` and `SequenceFilter`
* [`sequence`](https://kotlinlang.org/docs/sequences.html#from-chunks) - Builds a Sequence lazily _yielding_ values one by one.
* `suspend fun yield(value: T)` - Yields a value to the `Iterator` being built and suspends until the next value is requested.

## <a name="aula-28">Lesson 28 - Closeable</a>

* [The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
* A _resource_ is an object that must be _closed_ after use.
* [Kotlin `use{}` extension](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/use.html)
* [`Cleaner`](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ref/Cleaner.html) - manage cleaning actions.
   * `public Cleanable register(Object obj, Runnable action)` - Registers an object and a cleaning action, i.e. `Runnable`
   * `Cleanable` has a single method `clean()` that runs the cleaning action and unregisters the cleanable.
*  Explicitly invoke the `clean()` method when the object is closed or no longer needed.
*  If the `close()` method is not called, the cleaning action is called by the `Cleaner`.

## <a name="aula-29">Lesson 29 - Exercises with lazy sequences</a>

1. `fun <T> Sequence<T>.concat(other: Sequence<T>) = Sequence<T>`
2. `fun <T : Any?> Sequence<T>.collapse() = Sequence<T>`
3. `fun <T> Sequence<T>.window(size: Int) = Sequence<Sequence<T>>`

## <a name="aula-30">Lesson 30 - Generics and Type Erasure</a>

* _Type Erasure_:
  * Replace all type parameters in generic types with their bounds or `Object`
  * Insert type casts (i.e. bytecode `checkcast`) if necessary to preserve type safety.
* _Type Erasure_ and the need of parameter `destination: KClass<T>`
* Inline functions and [Reified type parameters](https://kotlinlang.org/docs/inline-functions.html#reified-type-parameters)
  to allow the use of `T::class`
