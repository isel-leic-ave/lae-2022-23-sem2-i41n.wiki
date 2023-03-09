**Lessons:**
* _01-03-2022_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#aula-01)
* _03-03-2022_ - [Lesson 02 - Java Type System, Components and Metadata](#aula-02)
* _08-03-2022_ - [Lesson 03 - Kotlin to JVM](#aula-03)
* _08-03-2022_ - [Lesson 04 - Unmanaged versus Managed](#aula-04)
* _..-03-2022_ - [Lesson 05 - Programming with Metadata](#aula-05)
---


**Bibliography** - 
[The Well-Grounded Java Developer, Second Edition](https://www.manning.com/books/the-well-grounded-java-developer-second-edition):
* 1.1 - The language and the platform
* 1.2 - The new Java release model
* 4.1 - Class loading and class objects
* 4.2 - Class loaders
* 4.3 - Examining class files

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
* Using `javap -c -p AppKt.class` to inspect metadata and bytecodes definition of data class `Point`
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
  * IR - code in _intermediate representation_ (e.g. bytecodes, IL, other)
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
  * Software components = Metadata + IR (_intermediate representation_) (e.g. bytecodes)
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

## <a name="aula-05">Lesson 05 -  Programming with Metadata</a>
