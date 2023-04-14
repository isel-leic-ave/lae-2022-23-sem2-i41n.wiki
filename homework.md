Share your code with user `fmcarvalho` in a private Github repository named `isel-lae-2023-your_number`.

## Homework 01 - Kotlin and Java interoperability (_3-3-2023_)

Use `javap -c AppKt` to analyze the resulting bytecode of `AppKt.class` of `lesson04-homework`, which depends of a `Date` class. 

Implement a java class `Date` that satisfies the execution of `AppKt`.

## Homework 02 - Java static members (_8-3-2023_)

Use `javap -c Person.class` to analyze the resulting bytecode of `Person.class` of `lesson03-static-members`
and complete `App.java` to access the count method of Person type.

Then, implement in java an equivalent class `Person.java` and remove the latter `Person.kt`

## Homework 03 - Reflection (_11-3-2023_)

Analyze the program `lesson05-reflect/App.java` and check the output of its execution with the next 
command (update it according to the location of your Kotlin folder):

* Linux/Mac: `java -cp '.:/Users/miguelgamboa/Library/Application Support/JetBrains/IntelliJIdea2022.2/plugins/Kotlin/kotlinc/lib/*' App`
* Windows: `java -cp ".;C:\Program Files\JetBrains\IntelliJ IDEA 2021.3.3\plugins\Kotlin\lib\*" App`

Implement an utility function `Object printCallParameterlessMethod(Appendable out, Class<?> receiverClass, Method m)` that 
prints the result of invoking the given method `m`. 
**NOTICE** you should create and pass an instance of `receiverClass` for instance methods.

Change the method  `printMethods(Appendable out, Class<?> clazz)` to call your `printCallParameterlessMethod` for
every parameterless method with return type different of `void.class`.

## Homework 04 - Reflection (_15-3-2023_)

Solve the issue in the program of lesson 6 that throws the exception: `NoSuchMethodException: com.squareup.javapoet.FieldSpec.<init>()`.

Modify `App.printCallParameterlessMethod` to invoke instance methods only for classes with a parameterless constructor.

## Homework 05 - Bytecode (_12-4-2023_)

Write in Java the equivalent to function `bar` defined in `Foo.class` of `lesson14-bytecode-hw`.


## Homework 06 - Cojen Maker (_14-4-2023_)

Replace the reflect invocation to `mul` in `lesson15-cojen-maker` with an interface call.
To that end, make `MyDynamicType` implement an interface with a method `int mul(int)`and
then you may cast `target` to your interface and call `mull` directly.
