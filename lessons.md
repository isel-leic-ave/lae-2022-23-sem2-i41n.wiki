**Lessons:**
* _01-03-2022_ - [Lesson 01 - Introduction and Modern VMs, e.g. JVM, Node](#aula-01)
* _..-03-2022_ - [Lesson 02 - Kotlin and the Java Type System](#aula-02)
* _..-03-2022_ - [Lesson 03 - Components and Metadata](#aula-03)
* _..-03-2022_ - [Lesson 04 - Programming with Metadata](#aula-04)

---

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

## <a name="aula-02">Lesson 02 - Kotlin and the Java Type System</a>

* Managed Runtime:
  * Software components = Metadata + IR (_intermediate representation_) (e.g. bytecodes)
  * Portability - Compile once and run everywhere.
  * Jitter - Just-in-time compiler
  * Safety - NO invalid memory accesses
  * GC - Garbage Collector.
  * ClassLoader and CLASSPATH - dynamic and lazy load.
* [CLASSPATH](https://docs.oracle.com/javase/tutorial/essential/environment/paths.html)
* Interoperability Java <> Kotlin supported by JVM.
* Using `javap -p Point.class` to inspect metadata
* Using `javap -c -p Point.class` to inspect metadata and bytecodes.
* Definition of data class `Point`
  * Kotlin properties  `x`, `y` and `module` map to methods `getX()`, `getY()` and `getModule()`.
***
* **Type System** - Set of rules and principles that specify how types are defined and behave.
* **Types** are defined through **Classes** or **Interfaces**
  * On JVM types are defined through Classes.
* Classes have **Members**.
* **Members** in JVM may be **Fields** or **Functions** (aka as _methods_).
* **Members** in Kotlin may be **Properties** or **Functions**.
* There are NO **Properties** at JVM level.
* A Kotlin property may generate: 
  * Backing field -- accessed with `getfield` bytecode.
  * Getter, i.e. function `get...` -- called with `invoke...` bytecode.
  * Setter, i.e. function `set...` (if defined with `var`).
* Kotlin `val` `<=>` Java `final`.
* `Any` `<=>` Java `Object`, which is the base class of all classes.
* Implicit call to base constructor `...: Any()`:
  * bytecodes: `invokespecial Object.<init>()`
* `new` in Java and `new` in _bytecodes_.
* `new` is implicit in Kotlin.

## <a name="aula-03">Lesson 03 - Components and Metadata</a>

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

## <a name="aula-04">Lesson 04 -  Programming with Metadata</a>

* **Reflection**  _object oriented_ API for _metadata_
* Java Reflection API (`java.lang.reflect`): `Class`, `Member`, `Method` and `Field`.
***
* `KClass` is representing a type in Kotlin, whereas `Class` is representing a type in JVM.
* `KClass` `--- .java --->` `Class`
* `Class` `---- .kotlin --->` `KClass`
* `ClassLoader` and `URLClassLoader`
* `loadClass(): Class`
* `Closeable` interface and Kotlin extension `use()`

