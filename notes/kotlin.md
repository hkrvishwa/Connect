
# Kotlin 

 Concise: Reduces boilerplate code by roughly 40% compared to Java.
    using data clasess,setter,getter

 Null Safety: Prevents NullPointerException errors by making ?.

 Interoperable: Has 100% bidirectional compatibility with Java.

 Multi-Paradigm: Combines Object-Oriented and Functional programming styles



#### Kotlin Variables & Types
val: Declares a read-only (immutable) local variable that cannot be reassigned after initialization.

var: Declares a mutable variable that can be reassigned with new values later in the code.

Type Inference: Automatically determines a variable's data type at compile-time based on its assigned value.

Explicit Types: Manually defining the variable's type using a colon and type name during declaration.

Int: A 32-bit signed integer used for whole numbers between -2 billion and 2 billion.

Long: A 64-bit signed integer used for very large whole numbers exceeding Int limits.

Short: A 16-bit signed integer used to save memory in large arrays of small numbers.

Byte: An 8-bit signed integer used for raw binary data and small integer values.

Float: A 32-bit single-precision floating-point number used for decimals requiring 6-7 digits of precision.

Double: A 64-bit double-precision floating-point number used for highly precise decimals with 15-16 digits.

Boolean: A logical data type that holds only one of two possible values: true or false.

Char: Represents a single 16-bit Unicode character enclosed in single quotation marks.

String: An immutable sequence of characters enclosed in double quotation marks used to store text.

Any: The root of the Kotlin class hierarchy, meaning every Kotlin class inherits from it.

Unit: Represents a type that returns no meaningful value, equivalent to void in Java.

Nothing: A special type representing a value that never exists, used for functions that always throw exceptions.

Type Conversion: The process of explicitly converting a number from one type to another using helper functions like toInt().

Constants: Compile-time values defined with const val that are hardcoded and cannot change at runtime.

#### Kotlin Operators
Arithmetic Operators: Performs math calculations like addition. 1 + 2

Assignment Operators: Assigns values to a variable. x = 5

Comparison Operators: Checks if a value is greater or less. x > y

Logical Operators: Combines conditions with AND/OR. a && b

Unary Operators: Flips a number's positive or negative sign. -x

Increment and Decrement: Adds or subtracts one from a variable. x++

Range Operators: Creates a bounded sequence of values. 1..10

Membership Operators: Checks if a value is inside a collection. x in list

Equality Operators: Checks if two values are structurally equal. a == b

Referential Equality: Checks if two references point to the same object. a === b

#### Kotlin Strings
String Basics: Immutable sequence of characters stored in a single text object. "text"

String Templates: Immutable evaluation of variables directly inside a string using a dollar sign. "$name"

String Interpolation: Immutable calculation of expressions inside a string using curly braces. "${x + y}"

Multiline Strings: Immutable raw text block enclosed in triple quotes that preserves newlines. """text"""

String Functions: Read-only operations on immutable strings that always return a new string. "a".uppercase()

String Comparison: Value-based matching of immutable strings using structural equality. "a" == "b"

StringBuilder: A mutable object used to efficiently modify, append, and build text without creating new string instances. append("a")

length: Returns the total count of characters in an immutable string. "hi".length

trim(): Returns a copy of the immutable string with leading and trailing whitespace removed. " a ".trim()

trimIndent(): Returns a copy of the immutable multiline string with a common minimal indent removed.(beginning of lines) """ x """.trimIndent()

indexOf(): Returns the zero-based index of the first occurrence of a character. "abc".indexOf('b')

substring(): Extracts a specific part of an immutable string , "abcd".substring(1, 3) results in "bc"

"abcd".slice(1..3) results in "bcd", here 1 and 3 index in inclusive

buildString { }: mutable StringBuilder internally to construct an immutable string. buildString { append("a") }

replace(): Returns a string where all occurrences of a target substring are replaced with a replacement. "aba".replace("a", "x")

split(): Splits the string into a list of substrings around occurrences of the specified delimiter. "a,b".split(",")

startsWith(): Returns true if the string starts with the specified prefix prefix. "abc".startsWith("ab")

endsWith(): Returns true if the string ends with the specified suffix suffix. "abc".endsWith("bc")

contains(): Returns true if the string contains the specified character sequence. "abc".contains("b")

reversed(): Returns a string with the characters in reverse order. "abc".reversed()

first(): Returns the very first character of the string. "abc".first()

last(): Returns the very last character of the string. "abc".last()

dropLast(): Returns a string with the last N characters removed. "abcd".dropLast(1)

take(): Returns a string containing the first N characters. "abcd".take(2)

takeLast(): Returns a string containing the last N characters. "abcd".takeLast(2)

repeat(): Returns a string containing the original text repeated the specified number of times. "Hi".repeat(3)

padStart(3, '0'): Places characters at the beginning. "5" becomes "005" (total length 3).

padEnd(3, '0'): Places characters at the end. "5" becomes "500" (total length 3).

#### Kotlin Conditional Statements
if: Executes a block of code only if the specified boolean condition is true. if (x > 0) { }

if-else: Executes one block if the condition is true, and an alternative block if it is false. if (x > 0) a else b

if Expression: Evaluates to a value from the chosen block, replacing the traditional ternary operator. val max = if (a > b) a else b

Nested if: An if statement placed inside another if block to check sequential, dependent conditions. if (a) { if (b) { } }

when: Evaluates a variable against multiple branches sequentially, acting as a powerful replacement for the switch statement. when(x) { }

when Expression: Returns a value from the matching branch, requiring an else branch to guarantee a result. val res = when(x) { 1 -> "one" else -> "other" }

when with Ranges: Checks whether a value falls inside or outside a specific interval using the in or !in keywords. in 1..10 -> println("match")

when with Types: Checks or smart-casts the data type of an object using the is or !is keywords. is String -> println("text")

Inside the when Condition (Branch Types)

The when construct can match conditions using:

Constants / Literals: Exact values like 1, "hello", or true.

Multiple Values: Grouped matching separated by commas like 1, 2, 3 ->.

Expressions: Dynamic runtime results like getLowLimit() ->.

Ranges: Intervals checked via in 1..10 ->.

Types: Class hierarchy matches checked via is String -> (which also smart-casts the variable).

No Argument: Evaluates branches as raw boolean expressions like an if-else if chain when written as when { x == y -> ... }

#### Kotlin Loops & Control Transfer
for: Iterates over any item that provides an iterator, such as a collection, array, or range. for (i in 1..5)

while: Repeatedly executes a block of code as long as its boolean condition remains true. while (x > 0)

do-while: Executes the body block once first, then repeatedly checks the condition before looping again. do { } while (x > 0)

Ranges: Creates an inclusive sequence of numbers from start to finish using the double-dot operator. 1..5 (1, 2, 3, 4, 5)

until: Creates a half-open range of numbers where the final upper bound number is excluded. 1 until 5 (1, 2, 3, 4)

downTo: Creates a range that counts backward down to a smaller target number. 5 downTo 1 (5, 4, 3, 2, 1)

step: Changes the iteration interval or gap size between consecutive numbers in a range loop. 1..5 step 2 (1, 3, 5)

break: Terminates the nearest enclosing loop instantly and moves execution to the line right after it. break

continue: Skips the remaining lines in the current loop iteration and moves directly to the next cycle. continue

Labels: An identifier suffix using the @ symbol to mark a specific outer loop for tracking. loop@ for (...)

Labeled Break: Jumps completely out of an outer loop that has been marked with a corresponding label. break@loop

Labeled Continue: Skips the current cycle of a marked outer loop and proceeds to its next iteration. continue@loop

#### Kotlin Functions
Function Declaration: Defines an executable block of code using the fun keyword followed by the function name. fun greet() {}

Function Parameters: Inputs defined with explicit types using Pascal notation name: Type inside the function signature. (x: Int, y: Int)

Return Types: Decided at the end of the function signature after a colon to declare the output data type. fun sum(): Int

Unit Functions: Functions that return no meaningful value, where the Unit return type declaration is completely optional. fun log(): Unit

Single-Expression Functions: Shorthand syntax omitting braces and return when a function body consists of a single statement. fun double(x: Int) = x * 2

Default Arguments: Pre-assigned values for parameters that allow omitting them when calling the function. fun build(id: Int = 0)

Named Arguments: Specifying the parameter name explicitly during invocation to pass arguments in any order or skip defaults. build(id = 5)

vararg: Allows passing a variable, comma-separated number of arguments of the same type into a single parameter array. fun printAll(vararg strings: String)

Function Overloading: Creating multiple functions with the exact same name but differing parameter numbers, types, or arrangements. fun draw(x: Int) / fun draw(s: String)

Local Functions: A nested function declared inside the body of another function to encapsulate and hide helper logic. fun outer() { fun inner() {} }

Recursive Functions: A function that solves a problem by continually invoking calls to itself with modified arguments. fun steps(n: Int) { steps(n-1) }

Tail Recursive Functions: A performance-optimized recursion using tailrec where the compiler optimizes the self-call into a fast, safe loop. tailrec fun search()


#### tailrec fun
In regular recursion, each self-call adds a new frame to the call stack. If the recursion goes too deep, the application crashes with a StackOverflowError.
When you prefix a function with the tailrec modifier, the Kotlin compiler automatically optimizes the code behind the scenes. 
It rewrites your recursive function into a standard, fast while loop, which uses zero extra stack memory and prevents crashes.


#### Lambdas

• Lambda Expressions: Function literals that are not declared but passed immediately as an expression.
```kotlin
val sum = { a: Int, b: Int -> a + b }
```

Lambda Type Inference: The compiler deduces lambda input and output types from the context variable declaration.
```kotlin
val greet: () -> String = { "Hi" }
```

Trailing Lambda
```kotlin
fun runTask(action: () -> Unit) {
action()
}

//we can call using trailing lambda
runTask {
println("Hello")
}
```

#### closure
A closure is a lambda/function that captures and accesses variables from its surrounding scope, even though those variables are declared outside the lambda
```kotlin
var c = 0
val increase = {
    c++
}
```

#### Higher-Order Function

A higher-order function is a function that does at least one of these:
Takes another function/lambda as a parameter
Returns another function

fun trace(block: () -> Unit)
fun pick(): () -> Int = { 42 }

#### Function Reference
A function reference lets you refer to an existing function without calling it.
Use the :: operator before the function name.
It is useful when passing an existing function to another function.

```kotlin
fun printName(name: String) {
println(name)
}

val names = listOf("John", "Alex")
names.forEach(::printName)
```

#### Bound Function References
Bound function reference = function reference tied to one particular object
```kotlin
class User(val name: String) {
fun printName() {
println(name)
}
}

val user = User("Vishwanath")
val print = user::printName
print() // Vishwanath
```
#### UnBound Function References
Unbound Function References: Referencing a class member function where the object instance must be passed as the first parameter. String::uppercase

#### inline
inline: Tells the compiler to copy the function's bytecode directly into the call site to eliminate lambda allocation overhead. inline fun run(block: () -> Unit)

#### infix
infix: Allows calling a single-parameter member or extension function without using parentheses or dots. 
```kotlin 
infix fun Int.add(x: Int) = this + x (used as 1 add 2)
```

#### inline infix combine
```kotlin
inline infix fun Int.add(other: Int): Int {
    return this + other
}
val result = 10 add 20
println(result) // 30
```
#### Extension
Adds new functionality to an existing class without inheriting from it or modifying its source code. 
fun String.shout() = this + "!"
```kotlin
fun String?.orDefault(default: String = "Guest"): String {
    return if (this.isNullOrBlank()) default else this
}

// Nullable extension property
val Int?.isPositive: Boolean
    get() = this != null && this > 0

fun main() {
    val name: String? = null
    val count: Int? = null

    // Notice NO '?.' is needed when calling!
    println(name.orDefault())  // Output: Guest
    println(count.isPositive)  // Output: false
}
```
member extensions are extension functions or properties declared inside another class (or interface)  
```kotlin
class Host {
    fun printInfo() = println("Host info")

    fun Target.inspect() {
        printInfo()           // Calls Target.printInfo() (extension receiver wins)
        this@Host.printInfo() // Calls Host.printInfo() (dispatch receiver)
    }
}

class Formatter(val prefix: String) {
    fun String.addPrefix() = "$prefix: $this"

    fun formatMessage(msg: String): String {
        return msg.addPrefix() // Works directly because 'this' is Formatter
    }
}
//access extension member fun outside class
fun main() {
    val formatter = Formatter("INFO")

    // Option A: Using with()
    val result1 = with(formatter) {
        "System started".addPrefix() // Output: INFO: System started
    }

    // Option B: Using run() (especially useful if formatter is nullable: formatter?.run { ... })
    val result2 = formatter.run {
        "User logged in".addPrefix() // Output: INFO: User logged in
    }
}

//another way to access
fun useFormatter(prefix: String, block: Formatter.() -> Unit) {
    Formatter(prefix).block()
}

fun main() {
    useFormatter("WARN") {
        println("Low memory".addPrefix()) // Output: WARN: Low memory
    }
}

inline fun <T, R> with(receiver: T, block: T.() -> R): R {
    return receiver.block()
}

// 2. Your custom 'useFormatter' (specialized for Formatter)
fun useFormatter(prefix: String, block: Formatter.() -> Unit) {
    Formatter(prefix).block()
}
```
If a class already has a member function with the exact same name and parameter signature as an extension function, the member function always takes priority   


### Operator fun
An operator function lets you define how operators like +, -, *, [], ==, etc. behave for your own classes.
You use the operator keyword with predefined function names such as plus, minus, or times.
Kotlin automatically converts an operator expression such as a + b into the corresponding function call a.plus(b)

```kotlin
data class Money(val amount: Int) {

    operator fun plus(other: Money): Money {
        return Money(amount + other.amount)
    }
}
val m1 = Money(100)
val m2 = Money(200)
val total = m1 + m2
println(total) // Money(amount=300)
```

a + b       → a.plus(b)
a - b       → a.minus(b)
a * b       → a.times(b)
a / b       → a.div(b)
a % b       → a.rem(b)

a[i]        → a.get(i)
a[i] = x    → a.set(i, x)

a++         → a.inc()
a--         → a.dec()

a > b       → a.compareTo(b) > 0
a in b      → b.contains(a)

#### noinline
noinline: Used inside an inline function to prevent a specific lambda parameter from being inlined, allowing it to be stored or passed around.
noinline → only for lambda parameters, not Int, String, objects, or normal variables.
```kotlin
inline fun test(a: () -> Unit, noinline b: () -> Unit)
```

#### crossinline
crossinline = "Inline this lambda, but don't let it return out of my outer function.
inline      → lambda is inlined; non-local return can be allowed
noinline    → lambda is NOT inlined
crossinline → lambda is inlined, but non-local return is NOT allowed

```kotlin
inline fun execute(action: () -> Unit) {
    action()
}

fun test() {
    execute {
        println("Hello")
        return          // exits test()
    }

    println("Done")     // not executed
}

//crossinline
inline fun execute(crossinline action: () -> Unit) {
    action()
}

fun test() {
    execute {
        println("Hello")
        return          // Compile-time error
    }
    println("Done")
}
//crossinline keeps the lambda eligible for inlining, but prevents it from doing a non-local return.
```
#### Scope Functions
• let: Uses it and returns the lambda result—best for null-checks (?.let) and transforming values.  
• run: Uses this and returns the lambda result—best for configuring an object while computing a new result.      
• with: Uses this and returns the lambda result—best for grouping multiple function calls on an already-initialized, non-null object.  
• apply: Uses this and returns the object itself—best for initializing or configuring an object's properties.      
• also: Uses it and returns the object itself—best for side effects like logging or debugging inside call chains.  
```kotlin
data class User(var name: String = "", var age: Int = 0)

fun main() {
    val user = User().apply { name = "Ananya"; age = 25 } // 1. apply: configure & return object
        .also { println("Created: $it") }                 // 2. also: side-effect & return object

    val summary = with(user) { "$name ($age)" }           // 3. with: group calls & return result
    val nameLen = user.name.let { it.length }             // 4. let: transform/null-check & return result
    val isAdult = user.run { age >= 18 }                  // 5. run: compute result using 'this'
}
```

#### Exception
try Wraps a block of code that might throw an error or exception during runtime execution try { 1/0 }

catch Intercepts and handles a specific exception thrown from the preceding try block catch(e: Exception) { }

finally Executes its code block guaranteed every time, regardless of whether an exception was thrown or caught finally { close() }

throw Manually triggers and raises a specific exception instance to signal an application error throw IllegalArgumentException()

try Expression Evaluates the try-catch structure as an expression, returning the value of the last line of the successful or caught block val num = try { "1".toInt() } catch(e: Exception) { 0 }

Custom Exceptions Creating user-defined exception classes by inheriting from the base Exception or RuntimeException classes class MyException : Exception()

Multiple Catch Blocks Checking exceptions sequentially from top to bottom, moving from the most specific subclass to the most general catch(e: IOException) { } catch(e: Exception) { }

Exception Propagation Uncaught exceptions bubble up the call stack to parent calling functions until a matching try-catch block handles them

The finally block cannot return a value in Kotlin


#### Null Safety

Nullable Types Variables explicitly declared with a question mark to allow them to store null values val name: String? = null

Non-Nullable Types Standard variables that cannot hold null values and trigger a compiler error if you try to assign null val name: String = "abc"

Safe Call Operator Executes a property or method call only if the variable is not null, otherwise returning null safely name?.length

Elvis Operator Provides a fallback or default value when the expression on the left side evaluates to null val len = name?.length ?: 0

Not-Null Assertion Forcefully converts a nullable value to a non-nullable type, throwing a NullPointerException if it is null name!!.length

Safe Cast Attempts to cast an object to a target type and returns null instead of throwing an exception if the cast fails x as? String

lateinit A modifier allowing a **non-nullable , mutable** property to bypass constructor initialization and be initialized later before usage 

****lateinit cannot** be used with Kotlin **primitive-like types** such as Int, Boolean, Double, etc

lazy A delegate that computes a read-only property value only upon its first access and caches the result for future reads  
✅ Normally used with val  
✅ Can hold a non-nullable type  
✅ Can hold a nullable type  
✅ Works with primitive-like types such as Int, Boolean, Double  
✅ Works with objects such as String, User, List, etc.  
✅ Initialized only when accessed for the first time  

```kotlin
lateinit var x: String
val x by lazy { "hi" }
```

####  Array
Array<Int>(1) { 0 } creates a boxed object array (java.lang.Integer[]) which causes memory overhead val a = Array<Int>(1) { 0 }   
IntArray(1) { 0 } creates a high-performance raw primitive array (int[]) with zero boxing overhead val b = IntArray(1) { 0 }   
arrayOf(1, 2) infers a generic boxed wrapper object array rather than a primitive array type val c = arrayOf(1, 2)   
Array<Int> and arrayOf ,both have the exact same type, which is Array<Int>.   

#### Collections

List Definition Declare an explicit type reference for standard or mutable integer list variables   
val list: List<Int> = listOf(1, 2) or val mutableList: MutableList<Int> = mutableListOf(1, 2)   

HashMap Definition Instantiate an explicit generic hash map constructor to hold key-value configurations   
val hashMap: HashMap<Int, String> = hashMapOf(1 to "a") or val emptyMap = HashMap<Int, String>()   

ArrayList Definition Define an explicit dynamic array collection holding targeted data types   
val arrayList: ArrayList<Int> = arrayListOf(1, 2) or val emptyList = ArrayList<Int>()   

HashSet Definition Create a standalone hash table set structure with explicit data constraints   
val hashSet: HashSet<Int> = hashSetOf(1, 2) or val emptySet = HashSet<Int>()   

### List
1. filter   
It filters out elements that do not match the given condition   
```kotlin
val numbers = listOf(1, 2, 3, 4)
val evens = numbers.filter { it % 2 == 0 } // [2, 4]
```
   
2. map     
It transforms each element in the list using the provided transformation block.     
```kotlin
val numbers = listOf(1, 2, 3)
val doubled = numbers.map { it * 2 } // [2, 4, 6]
```

3. sorted  (sortedBy{} , sortedByDescending{})   
It returns a new list containing all elements sorted in ascending order.      
```kotlin
val numbers = listOf(3, 1, 4, 2)
val sortedList = numbers.sorted() // [1, 2, 3, 4]
```  

4. distinct  (distinctBy{}  )    
It removes all duplicate elements, returning only unique values.   
```kotlin
val numbers = listOf(1, 2, 2, 3, 3)
val unique = numbers.distinct() // [1, 2, 3]
```

5. first -> It returns the very first element of the list, or the first that matches a condition.
first{} , firstOrNull{} , last{} , sumOf{}
6. last -> It returns the very last element of the list, or the last that matches a condition.   
7. sum -> It calculates and returns the sum of all numerical elements in the list.  

8. any      
It returns true if at least one element matches the given condition.   
```kotlin
val numbers = listOf(1, 2, 3)
val hasEven = numbers.any { it % 2 == 0 } // true
```

9. all    
It returns true only if every single element matches the given condition.   
```kotlin
val numbers = listOf(2, 4, 6)
val allEven = numbers.all { it % 2 == 0 } // true
```

10. joinToString   
It flattens the list into a single readable string separated by a specific delimiter.   
```kotlin
val items = listOf("Apple", "Banana", "Orange")
val text = items.joinToString(", ") // "Apple, Banana, Orange"
```

11.flatMap   
It transforms each element into a collection and flattens all resulting collections into a single list
```kotlin
val nested = listOf(listOf(1, 2), listOf(3, 4))
val flat = nested.flatMap { it } // [1, 2, 3, 4]

data class Student(val name: String, val courses: List<String>)
val students = listOf(
    Student("Alice", listOf("Math", "Science")),
    Student("Bob", listOf("Science", "History"))
)
val allCourses = students.flatMap { it.courses } // [Math, Science, Science, History]
```

12.groupBy     
It groups elements into a Map based on a specific key selector function   
```kotlin
val words = listOf("apple", "apricot", "banana")
val grouped = words.groupBy { it.first() } // {a=[apple, apricot], b=[banana]}
```

12.partition   
It splits the collection into a Pair of two lists based on whether elements match a predicate   
```kotlin
val numbers = listOf(1, 2, 3, 4)
val (evens, odds) = numbers.partition { it % 2 == 0 } // evens=[2, 4], odds=[1, 3]
```
13.maxOrNull()  ,maxByOrNull{}      
It returns the largest element in the list, or null if the list is empty.       
14.minOrNull()    ,minByOrNull{}     
It returns the smallest element in the list, or null if the list is empty.   

15.associateBy   
It returns a Map where each element serves as a value, indexed by a custom key.   
```kotlin
val users = listOf("Alice", "Bob")
val userMap = users.associateBy { it.lowercase() } // {"alice"="Alice", "bob"="Bob"}
```

#### OOP (Object oriented programming)

##### Class
A class is blueprint that defines the structure, properties, and behaviors (functions) that the resulting objects will have.    
It acts as a custom data type that you can instantiate multiple times.   

##### Object 
An object is a concrete instance created from a class blueprint.      
Each object maintains its own independent copy of properties defined inside the class     

##### constructor
The primary constructor is part of the class header and directly declares fields.   
It is the most common and concise way to initialize a class with required parameters.  
class User(val name: String, var age: Int) // Primary constructor  

Secondary constructors provide alternative ways to instantiate a class, often to provide default values or handle varying inputs.   
They must explicitly delegate to the primary constructor using this.

execution order  
1. super constructor call (The parent class is created first).   
2. Primary constructor properties & init blocks (Executed in the order they appear in the class body).   
3. Secondary constructor body (Executed last)   


```kotlin
class Employee(val name: String) {
    var role: String = "Staff"
    // Secondary constructor taking an extra parameter
    constructor(name: String, role: String) : this(name) {
        this.role = role
    }
}
```

#####  Singleton Object (object keyword)
```kotlin
object DatabaseConfig {
    val url = "www.xyz.com"
}
DatabaseConfig().url //access
```

##### Companion Object
```kotlin
class TokenFactory {
    companion object {
        const val VERSION = "1.0"
        fun create() = "NEW_TOKEN"
    }
}
// Usage: Accessed directly using the class name
val currentVersion = TokenFactory.VERSION 
val token = TokenFactory.create()
```

##### Properties
The order must always be get() first, then set() directly under the property.   
Also, ensure you use the field keyword inside both blocks to read and write the actual value, or your code will crash from a stack overflow error   
```kotlin
class Employee {
    var salary: Double = 0.0
        // Custom getter: logs a message whenever the salary is read
        get() {
            println("Accessing salary data...")
            return field
        }
        // Custom setter: prevents setting a negative salary
        set(value) {
            if (value >= 0) {
                field = value
            } else {
                println("Invalid salary amount!")
            }
        }
}
```
use the field keyword (known as the backing field), which represents the actual data stored in memory.   
Do not use the property name inside the getter/setter, or you will cause an infinite loop   

##### Visibility Modifiers
private - it can only be accessed from inside that exact class body   
protected -  it allows subclasses (classes that inherit from it) to access it   
You cannot use protected at the top-level of a file, only inside classes    
internal -  If you make a class or function internal, it is visible to everything inside that project module but hidden if someone else imports your module as an external library     

var username: String = "Guest"    
private set // Getter is public, Setter is private    

#### Encapsulation
Encapsulation in Kotlin is the practice of bundling data (properties) and behavior (methods) into a single unit while using visibility modifiers (private, protected, internal, public) across properties, functions, constructors, and classes to hide internal implementation details and expose only a safe, controlled public interface

#### Inheritance 
Inheritance in Kotlin is an object-oriented programming mechanism that allows a new class (subclass/child) to reuse, extend, and modify the properties and behaviors of an existing class (superclass/parent). 

Unlike Java, all classes, functions, and properties in Kotlin are final by default—meaning they cannot be inherited or overridden unless explicitly marked with the open keyword  

```kotlin
open class Vehicle(val brand: String) {
    open val maxSpeed: Int = 100
    open fun drive() {
        println("$brand is driving at up to $maxSpeed km/h")
    }
}
class SportsCar(brand: String, override val maxSpeed: Int) : Vehicle(brand) {
    // makes this method open to further subclasses unless marked final
    override fun drive() {
        super.drive() // Optional: call parent implementation
        println("$brand switches to sport mode!")
    }
}
```

Constructor initialization 
```kotlin
open class Employee(val name: String, val id: Int)
// Case A: Primary constructor present
class Developer(name: String, id: Int, val language: String) : Employee(name, id)
// Case B: No primary constructor -> use 'super' in secondary constructors
class Manager : XYZClass {
    val department: String

    constructor(name: String, id: Int, department: String) : super(name, id) {
        this.department = department
    }
}
```

Overriding rules & edge cases 
• Stopping further overrides: An overridden member is implicitly open to grandchildren classes. To stop inheritance down the chain, mark it final override. 
• val vs. var overrides: You can override a val property with a var property (because val generates a getter, and var adds a setter), but you cannot override a var with a val. 
• Initialization order pitfall (Crucial): During object creation, the base class constructor executes before the derived class properties are initialized. Never access an open property inside a base class init block or constructor, or it will read the default uninitialized value (0 or null).  
```kotlin
open class Base {
    open val value: Int = 10
    init {
        // DANGER: Prints 0 when Derived is instantiated because Derived.value isn't initialized yet!
        println("Base init sees value: $value") 
    }
}
class Derived : Base() {
    override val value: Int = 42
}
```

1. Polymorphism applies to getters: In Kotlin, val value compiles down to a hidden backing field and a getValue() method. Because value is open and overridden in Derived, calling $value inside Base's init block actually invokes Derived's overridden getValue() method. 
2. Initialization order: A parent class (Base) is always initialized before its child class (Derived). 
3. Uninitialized backing field: When Base's init block runs, Derived's constructor and property initializers (= 42) have not executed yet. Therefore, Derived's backing field still holds the JVM default value for an Int, which is 0 (if it were a String, it would be null and could throw a NullPointerException). 

Resolving diamond conflicts
Kotlin supports single class inheritance (a class can only inherit from one superclass) to avoid the classic "diamond problem." However, a class can implement multiple interfaces. If a superclass and an interface define the same default method, you must explicitly resolve the conflict using super<Type>
```kotlin
open class Camera {
    open fun capture() = println("Capturing photo")
}
interface VideoRecorder {
    fun capture() = println("Recording video")
}
class Smartphone : Camera(), VideoRecorder {
    override fun capture() {
        super<Camera>.capture()        // Calls Camera's implementation
        super<VideoRecorder>.capture() // Calls VideoRecorder's implementation
    }
}
```

```kotlin
open class Shape {
    // Parent contract: guarantees you can READ 'color' (has a getter)
    open val color: String = "Transparent"
}
class Circle : Shape() {
    // Child fulfills the read contract AND adds the ability to WRITE (adds a setter)
    override var color: String = "Red"
}
fun main() {
    val circle = Circle()
    circle.color = "Blue"       // Works: accessed as Circle (var)
    println(circle.color)       // Outputs: Blue

    val shape: Shape = circle   // Upcast to parent type
    println(shape.color)        // Works: Shape only needs the getter (outputs: Blue)
    // shape.color = "Green"    // Compile error: Shape reference only exposes read access
    // if (shape is Circle) {
    //    shape.color = "Green"  // Works! Kotlin smart-casts 'shape' to 'Circle'
   //  }
}
```


Calling outer superclass methods (super@OuterClass)   
```kotlin
open class BaseScreen {
    open fun render() = println("Rendering base screen")
}
class HomeScreen : BaseScreen() {
    override fun render() = println("Rendering home screen")

    inner class RefreshButton {
        fun onClick() {
            render()                  // Calls HomeScreen.render()
            super@HomeScreen.render() // Calls BaseScreen.render() directly!
        }
    }
}
```

Covariant return types when overriding     
When overriding a function or val property, the subclass doesn't have to return the exact same type—it can return a more specific subtype (covariance)  
```kotlin
open class Animal
class Dog : Animal() {
    fun bark() = println("Woof!")
}
open class AnimalShelter {
    open fun adopt(): Animal = Animal()
}
class DogShelter : AnimalShelter() {
    override fun adopt(): Dog = Dog()
}
```


Favoring composition over inheritance (by delegation)  
When a class is final (the Kotlin default) and cannot be inherited, Kotlin makes composition effortless using the by keyword. A class can implement an interface by delegating all its methods to an internal instance, while overriding only what it needs:  
```kotlin
interface Printer {
    fun printHeader()
    fun printBody()
}
class StandardPrinter : Printer {
    override fun printHeader() = println("=== HEADER ===")
    override fun printBody() = println("Standard Body")
}
// Reuses StandardPrinter's implementation without inheriting from it!
class CustomBodyPrinter(delegate: Printer) : Printer by delegate {
    // Only override what needs to change; printHeader() is forwarded automatically
    override fun printBody() = println("Custom Body")
}
```

When you hold a child object using a base class reference (val obj: Base = Child()), you can only read, write, and call properties and functions defined in the base class, because the reference type controls what is visible at compile time. However, if the child class overrides any of those base members, the child's version will still execute at runtime. Members created exclusively inside the child class remain hidden and cannot be accessed directly through the base reference. To read, write, or call those child-specific members, you must first type-check or cast the reference to the child class using is (smart cast) or as? (safe cast)

#### Polymorphism  
 "many forms"—the ability for a single interface, superclass, or function name to represent different underlying implementations  

example for polymorphism are 
1.Overloading  
2.Overriding  
3.Generics   
4.Sealed Hierarchy  (Algebraic Polymorphism)   
5.Extension functions (Ad-Hoc Polymorphism via Extension Functions)     

Compile-Time Polymorphism   
methods overloading factors-> Number of parameters , Data types of parameters , Order of parameter types , Receiver type (for extension functions)
methods overloading will not effect -> Return type , Visibility modifiers

method overloading special case
fun process(items: List<String>) { ... }
fun process(items: List<Int>) { ... } // here parametrs type is different still  we get error

This error happens because Kotlin compiles down to Java bytecode, and the JVM erases generic type information (<String> and <Int>) at runtime

```kotlin
//solution 1
fun process(items: List<String>) {
    println("Processing strings")
}
@JvmName("processInts")
fun process(items: List<Int>) {
    println("Processing ints")
}
fun main() {
    process(listOf("A", "B")) // Calls the String version
    process(listOf(1, 2))     // Calls the Int version
}

//solution 2
fun process(items: List<*>) {
    when (items.firstOrNull()) {
        is String -> println("Processing strings")
        is Int -> println("Processing ints")
    }
}

//solution 3
inline fun <reified T> process(items: List<T>) {
    when (T::class) {
        String::class -> println("Processing strings: $items")
        Int::class -> println("Processing ints: $items")
        else -> println("Unsupported list type")
    }
}
```
 
Method overriding  
method overriding, the child method must strictly match the parent method's name, parameter types, and number of parameters, while the return type must be the same or a subtype.    
Return Type (Covariant Return Types) = If the parent returns String? (nullable), the child can return String (non-null), because String is a subtype of String?. The reverse is illegal    
Visibility Modifier =  Can stay the same or become more permissive (wider), but never more restrictive   

#### Abstraction

Abstraction in Kotlin is an object-oriented programming (OOP) principle that hides complex internal implementation details and exposes only essential features or contracts to the user. In Kotlin, abstraction spans from foundational OOP constructs like abstract classes and interfaces to advanced language features like sealed hierarchies, delegation, and generics   

abstract classes and abstract members are inherently open for inheritance  
They can hold both abstract members (no body/initial value) and concrete members (implemented methods and properties with backing fields).  
Abstract classes can have constructors and maintain state   
```kotlin
abstract class Vehicle(val brand: String) { // Constructor & concrete state
    abstract val maxSpeed: Int              // Abstract property (must be overridden)
    
    abstract fun drive()                    // Abstract method (no body)
    
    fun honk() {                            // Concrete method (inherited as-is)
        println("$brand goes beep!")
    }
}
class Car(brand: String, override val maxSpeed: Int) : Vehicle(brand) {
    override fun drive() {
        println("Driving $brand at up to $maxSpeed km/h")
    }
}
```

Interfaces
No Backing State. Interfaces cannot store state in backing fields or have constructors; properties in interfaces must either be abstract or provide custom getters/setters   
Default Implementations. Interface methods can include default bodies  
you can pass parameters (and even give them default values) to functions with bodies inside an interface.  
Conflict Resolution. If a class implements two interfaces with identical method signatures, it must override the method and use super<InterfaceName> to disambiguate   

```kotlin
interface Player {
    // ❌ ERROR: Property initializers are not allowed in interfaces
    // This tries to create memory (a backing field) to store "0"
    val score: Int = 0 
}
interface User {
    val lastName: String
    val fullName: String
        get() = "$firstName $lastName"
}
abstract class GameCharacter {
    // ❌ ERROR: Property must be initialized or be abstract
    var health: Int
    // ✅ FIX 1: Give it a default value (creates a backing field)
    var health: Int = 100
    // ✅ FIX 2: Mark it abstract (no backing field; child class must override it)
    abstract var health: Int
}
open class Person {
    // ❌ ERROR: Property must be initialized or be abstract
    // open var age: Int 

    // ✅ VALID: Must have an initial value (or a custom getter/setter)
    open var age: Int = 0
}
```


Functional (SAM) Interfaces   
A Single Abstract Method/member (SAM) interface—marked with fun interface—contains exactly one abstract method (though it can have multiple non-abstract methods). This allows you to instantiate the interface concisely using a lambda expression instead of an anonymous object   
```kotlin
// 1. Add 'fun' keyword (must have exactly ONE abstract method)
fun interface OnClickListener {
    fun onClick(buttonName: String)
}

fun setListener(listener: OnClickListener) {
    listener.onClick("Submit")
}

fun main() {
    // Clean, readable lambda! Kotlin handles the object creation under the hood.
    setListener { buttonName ->
        println("$buttonName clicked!")
    }

    //without 'fun' keyword in interface OnClickListener
    // Verbose boilerplate just to run one print statement!
    setListener(object : OnClickListener {
        override fun onClick(buttonName: String) {
            println("$buttonName clicked!")
        }
    })
}
```

#### Special Classes  = 1.Data classes
Data classes are designed purely to hold data. The compiler automatically generates boilerplate code so you don't have to write it   
The compiler generates equals(), toString(), copy() , hashCode()  and componentN() functions (which enable destructuring)   
The primary constructor must have at least one parameter marked with val or var. Data classes cannot be abstract, open, sealed, or inner    
Only properties declared in the primary constructor are used in the generated equals(), toString(), copy()  , hashCode()  ,  componentN() , implementations. Properties declared inside the class body are ignored by these functions.     
data class can implement interfaces and extend from an abstract or open class  
Pair and Triple are built-in Kotlin data classes for grouping 2 or 3 values together quickly without creating a dedicated data class.   


```kotlin
data class User(val id: Int, val name: String) {
    var activeSessions: Int = 0 // Ignored in equals(), toString(), copy()
}
fun main() {
    val u1 = User(1, "Aarav")
    val u2 = User(1, "Aarav")
    
    println(u1 == u2) // true (structural equality)
    println(u1)       // User(id=1, name=Aarav)
    
    // Copying with modification
    val u3 = u1.copy(name = "Priya")
    
    // Destructuring declaration
    val (userId, userName) = u3
    println("$userId: $userName") // 1: Priya
}
```
• Normal classes: equals() checks referential equality (memory address) because it inherits the default behavior directly from Any.  
• Data and value classes: The compiler automatically generates equals() to check structural equality using only the properties declared in the primary constructor.  
Unlike equals() and toString(), the copy() method is only generated for data class types and does not exist in normal classes       
hashCode() is inherited from the root Any class and returns an integer (Int) representing the object, with normal classes generating a hash from their memory address and data classes generating a hash from their primary constructor property values    
Its main job is to allow hash-based collections like HashMap, HashSet, and LinkedHashSet to store and retrieve objects quickly     
```kotlin
class NormalUser(val name: String, val age: Int)

data class DataUser(val name: String, val age: Int) {
    var role: String = "Member" // Ignored by auto-generated hashCode()
}

fun main() {
    val normal1 = NormalUser("Alex", 25)
    val normal2 = NormalUser("Alex", 25)
    println(normal1.hashCode() == normal2.hashCode()) // false (different memory addresses)

    val data1 = DataUser("Alex", 25)
    val data2 = DataUser("Alex", 25)
    println(data1.hashCode() == data2.hashCode())     // true (same primary constructor values)
}
//data class hascode kotlin genrates internally like this
override fun hashCode(): Int {
    var result = id.hashCode()
    result = 31 * result + (name?.hashCode() ?: 0) //if property is null , it takes '0'
    result = 31 * result + role.hashCode()
    result = 31 * result + active.hashCode()
    return result
}

data class User(val name: String, val age: Int) {
    var isActive: Boolean = true // Body property: NO component3() is generated!
}

val user = User("Alice", 25)
val (n, a) = user // Works automatically via component1() and component2()
val name = user.component1() //same order as priamary constructor in data class
val age = user.component2()
```

#### Special Classes  = 2.Enum classes
Enum classes represent a fixed, compile-time set of constants. In Kotlin, each enum constant is actually a singleton object instance of the enum class    
Enums can hold properties, define methods, implement interfaces, and even override methods per constant using anonymous classes     
Every enum constant has name (String) and ordinal (Int position), plus the modern entries property      
enum class can implement interfaces but can not extend from open/abstarct class,each enum constant has to implement interface method   
```kotlin
enum class OrderStatus(val isFinal: Boolean) {
    PENDING(false) {
        override fun nextStep() = "Awaiting payment"
    },
    SHIPPED(false) {
        override fun nextStep() = "In transit"
    },
    DELIVERED(true) {
        override fun nextStep() = "Order complete"
    }; // Semicolon required to separate constants from members

    abstract fun nextStep(): String
}
fun main() {
    val status = OrderStatus.SHIPPED
    println(status.isFinal)    // false
    println(status.nextStep()) // In transit
    println(status.name) //SHIPPED
    println(status.ordinal) // 1 , 0 = PENDING..etc
    for (item in OrderStatus.entries) {
        println("${item.ordinal}: ${item.isFinal} -> ${item.nextStep()}")
    }
}
```

#### Special Classes  =  3.Nested and inner classes
• Nested class (Default,class). Equivalent to Java's static class. It does not hold a reference to the outer class instance, preventing memory leaks.  
• Inner class (inner class keyword). Holds a reference to the outer class instance and can access its private properties and functions.  
inner class is tied to a specific instance of its outer class, so Kotlin forbids static-like members (companion object) inside inner classes.  
Yes, both nested and inner classes can extend classes and implement interfaces just like normal top-level classes in Kotlin.  
```kotlin
val nested = Outer.Nested()        // No Outer instance needed
val inner = Outer().Inner()        // Requires an Outer instance
println(inner.reveal())            // Accessing: Outer Secret
```
While an inner class can extend normal classes freely, if another class tries to extend an inner class, the subclass itself must also be an inner class inside the same outer class (or a subclass of the outer class), because an inner class cannot exist without an instance of its outer class.     
both nested and inner class can be extended by making it open keyword  

#### Special Classes  = 4.Object declarations
Creates a thread-safe singleton lazily on first access   
No primary or secondary constructors   
init block   
You cannot subclass an object   
An object can inherit from an open class, an abstract class, or implement one or more interfaces. If the parent class has a constructor, you pass the arguments right in the object header   
```kotlin
open class Logger(val tag: String)
interface Printable { fun printLog() }

// Valid: Singleton inherits from Logger and implements Printable
object AppLogger : Logger("APP_TAG"), Printable {
    override fun printLog() {
        println("Logging with $tag")
    }
}

//If you need singleton object with constructor then create class with singleton design pattern
```
#### Special Classes  = 5.Companion objec
Companion object. An object tied to a class, allowing you to call its members using the class name (like static methods), while still being a real object that can implement interfaces or inherit from an open class or an abstract class   
```kotlin
// 2. Companion Object implementing an interface
class Database private constructor() {
    companion object : Factory<Database> {
        override fun create(): Database = Database()
    }
}
```

####  Special Classes  = 6.Sealed classes and sealed interfaces
Sealed types represent restricted class hierarchies. Unlike enums (where each constant has only one instance with identical properties), subclasses of a sealed class can have multiple instances and completely different states/properties       
All direct subclasses must be declared in the same package and module. Because the compiler knows every possible subtype at compile time, when expressions do not require an else branch   
Yes, a Kotlin sealed class can extend a regular class (including another sealed class) and implement multiple interfaces.   
```kotlin
sealed interface NetworkResult<out T> {
    data class Success<T>(val data: T) : NetworkResult<T>
    data class Error(val code: Int, val message: String) : NetworkResult<Nothing>
    data object Loading : NetworkResult<Nothing> // Singleton state
}
fun renderUI(result: NetworkResult<String>) {
    // Exhaustive 'when': no 'else' branch needed
    when (result) {
        is NetworkResult.Success -> println("Data: ${result.data}")
        is NetworkResult.Error -> println("Error ${result.code}: ${result.message}")
        NetworkResult.Loading -> println("Spinner showing...")
    }
}
```

####  Special Classes  = 7.value class
A value class in Kotlin (declared with @JvmInline value class) is a lightweight wrapper around a single value that gives you type safety without runtime memory overhead.   
```kotlin
@JvmInline
value class UserId(val id: String) //property must  (val), never mutable (var).
//add secondary constructors
@JvmInline
value class OrderId(val id: String)

fun fetchOrder(userId: UserId, orderId: OrderId) {
    // At runtime, this compiles down to taking two raw Strings!
    println("Fetching order ${orderId.id} for user ${userId.id}")
}

fun main() {
    val user = UserId("U-123")
    val order = OrderId("O-999")

    fetchOrder(user, order) // Compiles
    // fetchOrder(order, user) // Compile-time error! Prevents bugs.
}
```
value class can implement interfaces, but it cannot extend other classes (nor can it be extended, as it is always final)   

You cannot declare extra properties with backing fields inside the class body, because a value class only holds one value in memory. However, you can declare computed properties (properties that only have a get()).     
```kotlin
@JvmInline
value class FullName(val name: String) {
    // ❌ Error: Value class cannot have properties with backing fields
    // val length = name.length 

    // ✅ Allowed: Computed property (no extra memory stored)
    val firstName: String
        get() = name.substringBefore(" ")
}
```
#### Generics 1.Generic classes and interfaces
A generic class in Kotlin is a class that works with a placeholder data type (<T>) instead of a fixed type like String or Int, letting you reuse the same class safely for any data type   
```kotlin
class Box<T>(private var item : T) {
    fun getItem() : T  = item
    fun updateItem(newItem : T) {
        item = newItem
    }
}
// val numberBox = Box(42)
// val numberBox = Box<Int?>(null) //type is required
//class CalculatorBox<T : Number>(val number : T) { ..allowing Number and its sub-type

interface Repository<T> {
    fun save(item : T)
    fun getAll() : List<T>
}
class NoteRepository : Repository<String> {..//Lock in a Specific Type (Non-Generic Class)
class MemoryRepository<T> : Repository<T> { ..// Keep the Class Generic
// If an interface has two placeholders like <T, ID>, a class can lock in one (e.g., Int) and leave the other (T) open
```

#### Generics 2.Generic functions and extension functions
```kotlin
// Converts an input of type T into an output of type R
fun <T, R> transform(input : T, converter : (T) -> R) : R {
return converter(input)
}

// Swaps two elements in ANY MutableList generic extension
fun <T> MutableList<T>.swap(index1 : Int, index2 : Int) {
   //.....
}
// Only accepts types that can be compared (Int, String, Double, etc.)
fun <T : Comparable<T>> findMax(a : T, b : T) : T {
    return if (a > b) a else b
}
//reified preserve type at runtime as java erases type at run time
// Upper bound ': Number' restricts T to numbers only
inline fun <reified T : Number> List<Any>.filterNumbersByType() : List<T> {
    val result = mutableListOf<T>()
    for (item in this) {
        if (item is T) { // ✅ Runtime type check works because of 'reified'
            result.add(item)
        }
    }
    return result
}
```
#### Generics 3.Generic properties
In Kotlin, generic properties are allowed ONLY as extension properties—regular (non-extension) properties cannot declare their own type parameters   
```kotlin
// '<T>' is used in the receiver type 'List<T>'
val <T> List<T>.secondOrNull : T?
    get() = if (this.size >= 2) this[1] else null
// you cannot create a write-only property with only set—every var property (including generic extension properties) is required to have a get() method.

// ❌ COMPILE ERROR: Type parameter of a property must be used in its receiver type
val <T> defaultValue : T? = null

//Partial Type Inference with Underscore
fun <T, R> createDefaultPair(value : T) : Pair<T, R?> {
    return Pair(value, null)
}

fun main() {
    // Kotlin infers T = String from "Hello", while you explicitly set R = Int
    val pair = createDefaultPair<_, Int>("Hello") // Pair<String, Int?>
}
```
#### Generics 4.Generic type aliases
```kotlin
// 1. Partial type application (fixing one type parameter, leaving the other open)
typealias StringMap<V> = Map<String, V>
typealias MutableStringMap<V> = MutableMap<String, V>

// 2. Simplifying deeply nested collections
typealias GroupedItems<K, V> = Map<K, List<V>>

// 3. Naming generic function types and callbacks
typealias Predicate<T> = (T) -> Boolean
typealias ResultCallback<T> = (Result<T>) -> Unit

// 4. Adding upper-bound constraints to generic parameters
typealias NumberList<T : Number> = List<T>

// --- Usage Example ---

fun <T> filterItems(
    items: GroupedItems<String, T>,
    predicate: Predicate<T>,
    onComplete: ResultCallback<StringMap<List<T>>>
) {
    val filtered: MutableStringMap<List<T>> = mutableMapOf()
    
    for ((category, list) in items) {
        filtered[category] = list.filter(predicate)
    }
    
    onComplete(Result.success(filtered))
}

fun main() {
    val inventory: GroupedItems<String, Int> = mapOf(
        "Electronics" to listOf(10, 25, 5),
        "Books" to listOf(50, 2, 18)
    )

    // Because aliases are interchangeable with the underlying types, 
    // standard library functions and lambdas work seamlessly.
    filterItems(
        items = inventory,
        predicate = { stock -> stock > 10 },
        onComplete = { result ->
            println(result.getOrNull()) // Output: {Electronics=[25], Books=[50, 18]}
        }
    )
}
```


#### Generics 5.Upper bounds (:) and  Multiple constraints
Restricting a type parameter to a specific supertype (e.g., <T : Number>) instead of the default Any?.   
use the where clause when a generic type parameter needs to satisfy more than one upper bound (like multiple interfaces, or one class and multiple interfaces) simultaneously   
```kotlin
class DataProcessor<T>(val item: T) where T : CharSequence, T : Comparable<T> {}
interface Repository<T> where T : Any, T : Comparable<T> { }
fun <T> sortAndPrint(list: List<T>) where T : CharSequence, T : Comparable<T> { }

val <T> T.isBlankAndComparable: Boolean
        where T : CharSequence, T : Comparable<T>
get() = this.isBlank()

fun <T, R> transform(input: T): R where T : CharSequence, T : Comparable<T>, R : Any
```

#### Generics 6.non-nullable types (T & Any)
This solves a Java interop conflict where a generic class allows null in general, but a single method uses @NotNull to reject it   
T & Any strictly banning null on a specific method or variable    
```java
public interface JavaProcessor<T> { //creation can be both null and non-null
    void process(@NotNull T item); // Method strictly forbids null
    T getLastItem();               // Method allows returning null
}
```
```kotlin
class KotlinProcessor<T> : JavaProcessor<T> { //accept nullable
    // 1. 'item' is strictly non-null, satisfying Java's @NotNull
    override fun process(item: T & Any) { 
        println(item.length) // Safe! Guaranteed not null.
    }

    // 2. Other methods can still use nullable T freely
    override fun getLastItem(): T? = null 
}

// 3. Users can still instantiate it with a nullable type!
val processor = KotlinProcessor<String?>() 
processor.process("Hello") // Works!
processor.process(null)    // Compiler Error! Caught safely at compile time.
```

#### Generics 7.varince
InVarince   
Invariance means MutableList<Dog> is not a subtype of MutableList<Animal>—even though Dog is a subtype of Animal   

Covariance
Covariance (out) allows a read-only generic type holding a specific subtype (like List<Int>) to be safely treated as a generic type holding its supertype (like List<Number>)   
```kotlin
class Box<out T>(val item: T) // Added 'out'

val dogBox: Box<Dog> = Box(Dog())
val animalBox: Box<Animal> = dogBox //VALID! Subtype -> Supertype works

class Box<out T>(
    val item: T,        // ✅ Allowed: 'val' only has a getter (T comes OUT)
    // var mutable: T   // ❌ Error: 'var' has a setter (T goes IN)
) {
    fun get(): T = item // ✅ Allowed: T is a return type (T comes OUT)

    // fun put(newItem: T) {} // ❌ Error: T is a parameter (T goes IN)
}

//val or var is optional in a primary constructor, unless you want to access that parameter inside a regular function
class Box<out T>(item: T) {
    // ✅ VALID: Used immediately to initialize a property
    private val storedItem: T = item
    init {
        // ✅ VALID: Used inside an init block
        println("Created with $item")
    }
    // ❌ ERROR: 'item' no longer exists by the time get() runs
    // fun get(): T = item 

    // ✅ VALID: Uses the saved property instead
    fun get(): T = storedItem
}
```

Contravariance  
Contravariance (in) allows a write-only generic type that accepts a supertype (like Printer<Number>) to be safely treated as one that accepts a specific subtype (like Printer<Int>)   
```kotlin
// 'in' means T only goes IN (used as a function parameter)
interface Printer<in T> {
    fun printValue(item: T)
}

class NumberPrinter : Printer<Number> {
    override fun printValue(item: Number) {
        println("Printing number: $item")
    }
}

fun main() {
    val numberPrinter: Printer<Number> = NumberPrinter()

    // ✅ VALID! Supertype (Printer<Number>) assigned to Subtype (Printer<Int>)
    val intPrinter: Printer<Int> = numberPrinter 

    intPrinter.printValue(42) // Safely passes an Int into NumberPrinter
}


class Consumer<in T>(
    item1: T,               // ✅ ALLOWED: Plain parameter (no getter generated)
    private val item2: T,   // ✅ ALLOWED: Private (outside code cannot call the getter)
    private var item3: T,   // ✅ ALLOWED: Private (outside code cannot read or write it)

    // val item4: T,        // ❌ ERROR: Public 'val' generates a public getter (T comes OUT)
    // var item5: T         // ❌ ERROR: Public 'var' ALSO generates a public getter (T comes OUT)
) {
    fun accept(newItem: T) {
        item3 = newItem     // ✅ ALLOWED: You can update a private var internally
    }
}

//Yes, you can return Any? inside a class with declaration-site contravariance
class Box<in T> {
    private var item: T? = null
    fun put(value: T) { // ✅ Allowed: T is in an "in" position
        item = value
    }
    fun getAsAny(): Any? { // ✅ Allowed: Return type is Any?, NOT T
        return item
    }
}
```

Use-site variance
Use-site variance (type projection) is when you apply out or in directly to a variable or function parameter of an invariant class (like MutableList<T>), temporarily restricting it to be read-only or write-only at that specific spot   
```kotlin
// 'from' only produces/ready only T (out) | 'to' only consumes/write only T (in)
fun <T> copyItems(from: MutableList<out T>, to: MutableList<in T>) {
    for (item in from) {
        to.add(item) // Reads T from 'from', writes T into 'to'
    }
    //item.add(..) // compile error
    //val data : Int = to[0] // compile error
    //val data : Any? = to[0] // Reading only guarantees Any?
}

fun main() {
    val ints: MutableList<Int> = mutableListOf(1, 2, 3)
    val numbers: MutableList<Number> = mutableListOf(9.9)

    copyItems(from = ints, to = numbers) // ✅ Copies Ints into a Number list safely!
}
```

#### Generics 8.Star-projections (*)
```kotlin
// T remembers the exact type you passed in!
// You can read AND write safely because T guarantees both bags have the exact same type
fun <T> swapItems(bag1: Bag<T>, bag2: Bag<T>) {
    val temp: T = bag1.get()
    bag1.put(bag2.get()) // ✅ Allowed: both bags hold the exact same type T
    bag2.put(temp)
}

fun main() {
    val intBag1 = Bag(10)
    val intBag2 = Bag(20)
    val stringBag = Bag("Hello")

    swapItems(intBag1, intBag2)   // ✅ Works! Both are Bag<Int>
    // swapItems(intBag1, stringBag) // ❌ ERROR: Cannot swap Int with String!
}


//You can read AND write anything, so Kotlin refuses to let you pass a Bag<Int> or Bag<String> into it
fun useJunkDrawer(bag: Bag<Any?>) {
    bag.put("A String") // ✅ Allowed!
    bag.put(999)        // ✅ Allowed! Anything can go into Bag<Any?>
    val x: Any? = bag.get()
}

fun main() {
    val junkBag: Bag<Any?> = Bag("Start")
    useJunkDrawer(junkBag) // ✅ Works!

    val intBag: Bag<Int> = Bag(42)
    // useJunkDrawer(intBag) // ❌ COMPILER ERROR! 
    // Why? Because useJunkDrawer would try to put "A String" into your Int bag!
}


// Accepts any Bag<...> (unlike Bag<Any?>), reads as Any?, and blocks all writing (unlike Bag<T> and Bag<Any?>)
fun peekInside(bag: Bag<*>) {
    // ✅ ALLOWED: You can read from it (comes out as Any? since we don't know what's inside)
    val mysteryItem: Any? = bag.get()
    println("Inside the bag: $mysteryItem")

    // ❌ COMPILER ERROR: Writing is completely blocked!
    // bag.put("Hello") // Blocked! What if 'bag' is actually a Bag<Int>?
    // bag.put(123)     // Blocked! What if 'bag' is actually a Bag<String>?
}

fun main() {
    val intBag: Bag<Int> = Bag(42)
    val stringBag: Bag<String> = Bag("Kotlin")

    peekInside(intBag)    // ✅ Works!
    peekInside(stringBag) // ✅ Works! Accepts ANY type of Bag!
}
//Bag<*> when you don't care what type is inside at all
//Bag<out T> , this preserve the type
```


Concept	Java Wildcard	Kotlin Equivalent	Role & Rule  
Covariance	List<? extends Number>	List<out Number> (or List<Number>)	Producer: Read Number, cannot write.  
Contravariance	List<? super Integer>	MutableList<in Int>	Consumer: Write Int, reads as Any?.   
Unbounded / Star	List<?>	List<*>	Unknown: Reads as Any?, cannot write.   
Invariance	List<Number>	MutableList<Number>	Exact match: Read and write Number.   

#### Generics 9.reified
Type erasure means that the Kotlin/Java compiler checks your generic types at compile time, and then completely deletes (erases) the <T> type arguments before generating bytecode—so at runtime, List<String> and List<Int> both look like a plain, raw List   

```kotlin
inline fun <reified T> isInstance(value: Any): Boolean {
return value is T // ✅ WORKS!
}
```

#### Generics 10.Recursive generics (F-bounded polymorphism)
Recursive generics (F-bounded polymorphism) is a pattern where a generic type parameter refers to itself in its own upper bound—written as class Builder<T : Builder<T>> or interface Comparable<T>—allowing a parent class or interface to return or accept the exact concrete subtype rather than the base type.   
```kotlin
// ❌ WITHOUT Recursive Generics
open class PersonBuilder {
    fun withName(name: String): PersonBuilder = this
}

class EmployeeBuilder : PersonBuilder() {
    fun withJob(job: String): EmployeeBuilder = this
}

fun main() {
    EmployeeBuilder()
        .withName("Alice") // Returns PersonBuilder!
        .withJob("Dev")    // ❌ COMPILER ERROR: Unresolved reference: withJob
}




// ✅ WITH Recursive Generics (F-bounded polymorphism)
@Suppress("UNCHECKED_CAST")
abstract class PersonBuilder<T : PersonBuilder<T>> {
    private var name: String = ""

    fun withName(name: String): T {
        this.name = name
        return this as T // Returns the exact concrete subclass T!
    }
}

class EmployeeBuilder : PersonBuilder<EmployeeBuilder>() {
    private var job: String = ""

    fun withJob(job: String): EmployeeBuilder {
        this.job = job
        return this
    }
}

fun main() {
    val employee = EmployeeBuilder()
        .withName("Alice") // Returns EmployeeBuilder!
        .withJob("Dev")    // ✅ WORKS! Method chaining preserved.
}




// Standard library definition:
// interface Comparable<in T> { operator fun compareTo(other: T): Int }
class Version(val number: Int) : Comparable<Version> {
    // 'other' is guaranteed to be Version, not String or Int!
    override fun compareTo(other: Version): Int {
        return this.number.compareTo(other.number)
    }
}

// Generic function using recursive bound to find the max of any Comparable type
fun <T : Comparable<T>> findMax(a: T, b: T): T {
    return if (a > b) a else b
}

fun main() {
    val maxVersion = findMax(Version(1), Version(2)) // ✅ Works!
    // findMax(Version(1), "v2") // ❌ COMPILER ERROR: Cannot compare Version to String
}
```
#### Delegation 1.Class or Interface delegation

Delegation is a design pattern where an object hands off a task or responsibility to another helper object instead of handling it directly   
```kotlin
interface MediaPlayer {
    val volume: Int
    fun play()
    fun stop()
}

class BasicPlayer : MediaPlayer {
    override val volume = 50
    override fun play() = println("Playing audio")
    override fun stop() = println("Stopped audio")
}

// Delegates 'volume' and 'stop()' to basicPlayer, but overrides 'play()'
class CustomPlayer(basicPlayer: MediaPlayer) : MediaPlayer by basicPlayer {
    override fun play() {
        println("Custom equalizer enabled!")
    }
}
```

#### Delegation 2.Property delegation
Property delegation lets a property hand off its get() and set() logic to a separate helper object using the by keyword, allowing you to reuse common property behaviors (like lazy loading, caching, or validation) without repeating boilerplate getters and setters.    
```kotlin
//private var data: String = "" or private val data: String = "" 
class MyDelegates(private var data: String = "") : ReadOnlyProperty<Any?, String> {
    //thisRef , object which owns the delegated property.
    //property,contains meta data
    override fun getValue(thisRef: Any?, property: KProperty<*>): String {
        
    }
}

val readOnlyString : String by MyDelegates("data value")

class MyDelegates(private var data: String = "Default Value") : ReadWriteProperty<Any?, String> {
    override fun getValue(thisRef: Any?, property: KProperty<*>): String = data

    override fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        data = value
    }
}

```
Property delegation (by ...) is useful when multiple properties share the same getting/setting logic and you want to avoid repeating boilerplate code across your classes.
Instead of copying the same custom getter, setter, caching, or validation logic into every property, you wrap it once in a delegate class and reuse it with by   
lazy delegation is strictly for val (read-only) properties and works with all data types—both primitives and complex objects (including nullable types)   
By default (LazyThreadSafetyMode.SYNCHRONIZED), it enters a synchronized lock so multiple threads don't compute it twice   

#### Delegation 3.Delegates.observable
Use observable when you want to trigger a side effect (like logging, updating UI, or notifying listeners) every time a var is assigned a new value    
```kotlin
import kotlin.properties.Delegates
class User {
var name: String by Delegates.observable("Guest") { prop, old, new ->
println("${prop.name} changed from '$old' to '$new'")
}
}

fun main() {
val user = User()
user.name = "Alice" // Prints: name changed from 'Guest' to 'Alice'
user.name = "Bob"   // Prints: name changed from 'Alice' to 'Bob'
}
//Even if you assign the exact same value—e.g., user.name = "Bob" again—the callback still triggers unless you add an if (old != new) check inside.
```
#### Delegation 4.Delegates.vetoable
Use vetoable when you want to inspect a proposed value and decide whether to accept or reject it.   
```kotlin
import kotlin.properties.Delegates
class BankAccount {
    var balance: Int by Delegates.vetoable(100) { _, old, new ->
        if (new >= 0) {
            true  // Accept the change
        } else {
            println("Rejected negative balance: $new. Keeping $old.")
            false // Veto (reject) the change
        }
    }
}

fun main() {
    val account = BankAccount()
    account.balance = 50   // Accepted -> balance is 50
    account.balance = -20  // Rejected -> balance remains 50
}


//ObservableProperty

// Custom delegate that validates AND only notifies on distinct changes
class DistinctPositiveInt(initial: Int, private val onChanged: (Int) -> Unit) :
    ObservableProperty<Int>(initial) {

    override fun beforeChange(property: KProperty<*>, oldValue: Int, newValue: Int): Boolean {
        return newValue > 0 && newValue != oldValue
    }

    override fun afterChange(property: KProperty<*>, oldValue: Int, newValue: Int) {
        onChanged(newValue)
    }
}

class Timer {
    var intervalMs: Int by DistinctPositiveInt(1000) { newInterval ->
        println("Restarting timer with interval: $newInterval ms")
    }
}
//1000 in the constructor does not invoke beforeChange or afterChange
//timer.intervalMs = 500 ,beforeChange runs
//500 > 0 (true) AND 500 != 1000 (true)
//Returns true, giving permission to proceed.
//ObservableProperty updates its stored value from 1000 to 500
//afterChange run
```

#### Delegation 4.Map Delegation
Map delegation in Kotlin lets you store class property values inside a Map (for val) or MutableMap (for var), using each property's name as the map key   
```kotlin
class User(private val data: Map<String, Any?>) {
    val name: String by data
    val age: Int by data
}

class Config(val map: MutableMap<String, Any?>) {
    var theme: String by map //// Cannot be edited  if it is val
    var notificationsEnabled: Boolean by map
}

fun main() {
    val userMap = mapOf(
        "name" to "Aarav",
        "age" to 25
    )

    val user = User(userMap)
    println(user.name) // Aarav
    println(user.age)  // 25



    val configMap = mutableMapOf<String, Any?>(
        "theme" to "light",
        "notificationsEnabled" to true
    )

    val config = Config(configMap)
    config.theme = "dark" // Updates configMap["theme"] to "dark"
}
```

#### Kotlin Contracts
Kotlin Contracts are a compiler feature (kotlin.contracts) that lets a function explicitly tell the Kotlin compiler guarantees about its behavior—enabling smarter null-safety smart casts and variable initialization checks.  
```kotlin
//Problem Contracts Solve
fun isValidString(str: String?): Boolean {
    return !str.isNullOrBlank()
}

fun printLength(text: String?) {
    if (isValidString(text)) {
        // ❌ Compiler error without a contract:
        // "Only safe (?.) or non-null asserted (!!.) calls are allowed on a nullable receiver"
        println(text.length)
    }
}

//Solution
@OptIn(ExperimentalContracts::class)
fun isValidString(str: String?): Boolean {
    contract {
        returns(true) implies (str != null)
    }
    return !str.isNullOrBlank()
}

fun printLength(text: String?) {
    if (isValidString(text)) {
        // ✅ Smart-casted automatically to non-null String!
        println(text.length)
    }
}


@OptIn(ExperimentalContracts::class)
inline fun runOnce(block: () -> Unit) {
    contract {
        callsInPlace(block, InvocationKind.EXACTLY_ONCE)
    }
    block()
}

fun setup() {
    val config: String
    runOnce {
        config = "Initialized" // ✅ Allowed ONLY because of InvocationKind.EXACTLY_ONCE
    }
    println(config)
}
```

#### Kotlin FLOWS
A Flow builder is a factory function in Kotlin Coroutines used to create a Flow stream   
1.flow { ... } general purpose flow builder   
2.val staticFlow = flowOf("Apple", "Banana") ,  fixed set of known values   
3.val listFlow = listOf(10, 20, 30).asFlow() , An extension function that converts existing collections, ranges, or sequences into a Flow   
4.channelFlow { ... } & callbackFlow { ... } , Use these when values are produced concurrently from multiple coroutines or from callback-based APIs   
//emptyFlow() is a built-in flow builder, When collecting an emptyFlow(), the collect { ... } lambda block never executes because there are no values emitted to trigger it, and the flow completes immediatel   

```kotlin
//collect fun
fun myFlows() : Flow<Int> = flow {
    println("Emitting 1")
    emit(1)
    println("Emitting 2")
    emit(2)
}
     suspend fun flowBuilder(){
         myFlows().collect { value ->
        delay(500)
        println("Collected $value")
    }
}
//flow executes sequentially on a single coroutine
// Output order: Emitting 1 -> Collected 1 -> Emitting 2 -> Collected 2
//producer (flow { ... }) and the collector (collect { ... }) run strictly one step at a time, waiting for each other to finish before moving on
//.collectIndexed { index, value ->.. also runs sequentially
```

###### flows -> collectLatest
```kotlin
//collectLatest fun is concurrent (not sequential) and runs the producer and the collector block in different coroutines
suspend fun collectLatest() {
    myFlows().collectLatest { value ->
        delay(500)
        println("Collected $value")
    }
}
//Emitting 1 , Emitting 2 , Collected 2
//collectLatest uses mapLatest fun internally
```

###### flows -> Terminal Operators 
val result = emptyFlow<String>().firstOrNull()
println(result) // Prints: null (instead of crashing)
//Unlike .first(), it prevents your app from crashing with a NoSuchElementException


###### flows -> single()
.single() is a strict terminal operator that expects a Flow to emit exactly one value and then complete, throwing an exception if the flow emits zero values or more than one value    
Unlike .first() (which grabs the first item and cancels the rest), .single() keeps listening after the first item just to verify that no second item arrives  
```kotlin
    val valid = flowOf("Success").single()
    println(valid) // Prints: Success

    // 2. Empty: Throws NoSuchElementException
    // emptyFlow<String>().single()

    // 3. Multiple items: Throws IllegalArgumentException ("Flow has more than one element")
    // flowOf("One", "Two").single()
//.singleOrNull() return null and 
//Yes, both .single() and .singleOrNull() hold the first emitted value in memory and keep waiting until the flow completes (or until a second item arrives)
```
###### flows -> toList() ,toSet()
val list: List<Int> = numberFlow.toList() //Collects all items in order (keeps duplicates)     
val set: Set<Int> = numberFlow.toSet() // Collects unique items only (removes duplicates)   

###### flows -> .count()
val numbers = flowOf(10, 25, 30, 45)     
val totalCount = numbers.count()               // Returns: 4     
val evenCount = numbers.count { it % 2 == 0 }  // Returns: 2 (10 and 30)  

###### flows -> .reduce()
val numbers = flowOf(1, 2, 3, 4)     
val sum = numbers.reduce { accumulator, value ->   
accumulator + value   
} , sum = 10  

###### flows -> .fold()  
val sumWithBonus = numbers.fold(initial = 100) { accumulator, value ->   
accumulator + value   
} , sumWithBonus = 110  

###### flows -> .withTimeoutOrNull()
val result = withTimeoutOrNull(1200L) {
    flow {
        for (i in 1..5) {
        delay(500L)
        emit(i)
        println("Emitted $i")
        }
    }.collect { println("Collected $it") }
    "Completed" // Returned if flow finishes within 1200ms
    }
// Prints 1 and 2, then times out. `result` will be null.

###### flows -> .Filtering operators
flowOf(1,2,3,4).filter{ it%2 == 0 } //Emits 2,4  
flowOf(1,2,3,4).filterNot{ it%2=0} //Emits 1,3  
flowOf(1, "hello").filterIsInstance<Int>()  //Emits 1  
flowOf(1, null).filterNotNull().collect { println(it) } //Emits 1  
flowOf("A", "B", "C", "D").take(2).collect { println(it) } // A , B    
flowOf(2, 4, 5, 6, 8).takeWhile { it % 2 == 0 } // Output: 2, 4    
flowOf(10, 20, 30, 40).drop(2) // Output: 30, 40   
flowOf(1, 2, 5, 2, 1).dropWhile { it < 3 } // Output: 5, 2, 1  
flowOf(1, 1, 2, 2, 1).distinctUntilChanged().collect { println(it) } // Output: 1, 2, 1 . Filters out consecutive duplicate values.     
.distinctUntilChangedBy { it.id }  
 
flowOf("kotlin", "KOTLIN", "Kotlin", "Java", "java")      
.distinctUntilChanged { old, new -> old.equals(new, ignoreCase = true) }     
.collect { println(it) } // Output: kotlin, Java  


###### flows -> Transforming Transforming
flowOf(1, 2, 3).map { it * 10 } // Output: 10, 20, 30  

flowOf("10", "abc", "25").mapNotNull { it.toIntOrNull() }  // Output: 10, 25  

flowOf("A", "B").transform { task -> emit(" $task1") }.collect {} //A1,B1   

flowOf("A").withIndex().collect { (index, value) ->} // index = 0 , value  = A  

flowOf(1,2).scan(0){acc,value -> acc + value} .collect { }  // Output: 0, 1, 3   
Works like fold, except it emits every intermediate accumulated result as a flow—including the initial    

flowOf(1, 2).runningReduce{ acc, value -> acc + value } .collect {  } //1,3   
If the upstream flow is empty, .runningReduce emits nothing, whereas .scan still emits its initial value     


###### flows -> Time & Rate Control
=> debounce()   
```kotlin

flow {
    emit("K")
    delay(100)
    emit("Ko")
    delay(100)
    emit("Kot")
    delay(400) // Pause > 300ms -> "Kot" is emitted!
    emit("Kotlin")
    // Flow completes -> "Kotlin" is emitted immediately
}.debounce(300L).collect { println(it) }
// Output:  Kot , Kotlin

searchQueryFlow
    .debounce(300L)               // Wait until user stops typing for 300ms
    .map { it.trim() }            // Clean whitespace
    .filter { it.length >= 2 }    // Ignore 1-character queries
    .distinctUntilChanged()       // Don't re-search identical text
    .flatMapLatest { query ->     // Cancel previous API call if user types again
        api.search(query)
    }
    .collect { results -> updateUi(results) }

```
1. Constant resetting: As long as items keep arriving faster than 300 ms apart, nothing gets emitted—the timer just keeps restarting from 0 on every emission.   
2. Only the latest survives: Intermediate objects ("A", "AB") are never queued; each new object overwrites the previous pending object.   
3. Instant flush on close: If the upstream flow completes or closes before the 300 ms finishes, debounce doesn't wait—it immediately emits whatever single object it was holding.   
4. You can also pass a dynamic lambda .debounce { item -> if (item.isEmpty()) 0L else 300L } to skip the delay when clearing a search box      


=> sample(periodMillis)   
Checks the flow on a strict periodic timer (e.g., every 500ms). At each tick, if new data arrived during that window, it emits only the latest item; if nothing new arrived, it emits nothing for that tick.      
```kotlin
flow {
    repeat(10) { i ->
        emit(i)
        delay(100) // Emits every 100ms: 0, 1, 2, 3, 4, 5, 6, 7, 8, 9
    }
}.sample(350L)
 .collect { println(it) } // output : 3, 6
```

=> .delayEach(timeMillis) (Custom Extension via .onEach)  
you can write it directly with .onEach { delay(timeMillis) }     
Flow is sequential by default, delaying inside .onEach suspends the upstream producer until the delay finishes   
```kotlin
// Optional helper extension
fun <T> Flow<T>.delayEach(timeMillis: Long): Flow<T> = onEach { delay(timeMillis) }

flowOf("A", "B", "C")
    .delayEach(500L)
    .collect { println("${System.currentTimeMillis()}: $it") }
// Output:
// (500ms) -> A
// (1000ms) -> B
// (1500ms) -> C
```

###### flows -> Lifecycle & Side-Effect Hooks

.onStart { ... }     
When it triggers -> Right before the flow starts collecting upstream.  	  
can emit -> Yes      
Receives exceptions? -> No    

.onEach { value -> ... }        
When it triggers -> Right before each individual value is passed downstream.   
can emit -> No (passes value through unchanged)    
Receives exceptions? ->No     

.onCompletion { cause -> ... }      
When it triggers ->After the flow finishes (normally, via exception, or via cancellation).    
can emit ->Yes (only if cause == null)    
Receives exceptions? ->Yes (cause: Throwable?)    

.onEmpty { ... }       
When it triggers ->After the flow completes normally without emitting a single item.      
can emit -> Yes        
Receives exceptions? -> No  

```kotlin
repository.fetchItems()
    .map<List<Item>, UiState<List<Item>>> { items -> UiState.Success(items) }
    .onEmpty { emit(UiState.Empty) }           // If upstream emitted nothing
    .onStart { emit(UiState.Loading) }         // Show spinner right away
    .onEach { state -> analytics.track(state) } // Log every state transition
    .catch { e -> emit(UiState.Error(e.message ?: "Unknown error")) }
    .onCompletion { hideNetworkIndicator() }   // Always clean up when done
    .collect { state -> render(state) }
```


###### flows -> Context Preservation & Threading
=> Context Preservation   
emit() must always be called from the same coroutine context that started collection(whichever coroutine calls .collect())  
```kotlin
// ❌ CRASHES AT RUNTIME:
// IllegalStateException: Flow invariant is violated:
// Flow was collected in [Main], but emission happened in [IO].
fun fetchUser(): Flow<User> = flow {
    withContext(Dispatchers.IO) {
        val user = api.getUser()
        emit(user) // ❌ Violates context preservation!
    }
}
```
=> flowOn()
.flowOn() is the proper way to change the execution context of a flow. It creates a concurrent boundary (with a buffer channel under the hood) that affects everything above (upstream of) it, while leaving everything below (downstream of) it untouched    
```kotlin
fun fetchUser(): Flow<User> = flow {
    // Runs on Dispatchers.IO
    val user = api.getUser()
    emit(user)
}.map { user -> enrichProfile(user) } // Still runs on Dispatchers.IO
    .flowOn(Dispatchers.IO)              // ⬆️ Everything ABOVE runs on IO
    .map { profile -> formatForUi(profile) } // ⬇️ Runs on Collector's context (e.g., Main)
```
=> .launchIn(scope) terminal operator
It launches the flow's collection inside the given CoroutineScope (such as viewModelScope or lifecycleScope) and returns a Job so you can cancel it if needed    
```kotlin
// Standard approach (nested):
viewModelScope.launch {
    repository.userUpdates
        .catch { e -> showError(e) }
        .collect { user -> updateUi(user) }
}

// Cleaner approach with .launchIn(), launchIn(scope + Dispatchers.IO)
repository.userUpdates
    .onEach { user -> updateUi(user) }
    .catch { e -> showError(e) }
    .launchIn(viewModelScope) // Starts collecting on viewModelScope's context
//It is typically paired with .onEach { ... } and .catch { ... } to avoid deeply nested launch { collect { ... } } blocks
```
```kotlin
repository.fetchItems()             // 1. Runs on Dispatchers.IO (via flowOn)
    .map { heavyParsing(it) }       // 2. Runs on Dispatchers.Default (via flowOn)
    .flowOn(Dispatchers.Default)
    .onEach { renderOnScreen(it) }  // 3. Runs on Main (from viewModelScope)
    .catch { showError(it) }        // 4. Runs on Main
    .launchIn(viewModelScope)       // Starts collection on Main
```

###### flows -> Exception Handling
=> Declarative .catch { e -> ... }    
.catch intercepts exceptions thrown by any operator above it in the pipeline and lets you log the error, rethrow it, or emit() a fallback value downstream       
.catch automatically ignores CancellationException so coroutine cancellation always propagates properly.      

=> try{..}catch()   
Wrapping .collect() in a traditional try-catch block catches exceptions thrown anywhere upstream as well as exceptions thrown inside the .collect block itself   

=> .retry(retries) { cause -> ... }   
.retry catches it and re-collects the entire upstream flow from the beginning up to retries times (defaults to Long.MAX_VALUE), as long as the predicate returns true    
if retries = 3 then the upstream flow can run a maximum of 4 times  including initial   
fails 3rd retry(4th upstream) retry stops catching the exception and throws it downstream to your collector (or a subsequent .catch block)        

=> .retryWhen { cause, attempt -> ... }   
.retryWhen gives you the zero-based attempt index (0L on the first failure, 1L on the second, etc.), making it ideal for exponential backoff and logging retry counts    

```kotlin
api.fetchUserFlow()
    .retry(retries = 3) { cause ->
        if (cause is IOException) true else false
    }
    .catch { e -> emit(User.GUEST) } // Runs only if all 3 retries fail
    .collect { user -> showUser(user) }

api.fetchUserFlow()
    .retryWhen { cause, attempt ->
        if (cause is IOException && attempt < 3) {
            val backoffMillis = 1000L * (attempt + 1) // 1s, 2s, 3s
            delay(backoffMillis)
            true // Retry upstream
        } else {
            false // Stop retrying and propagate the exception downstream
        }
    }
    .catch { e -> emit(User.GUEST) }
    .collect { user -> showUser(user) }
```

###### flows ->  Backpressure & Buffering
Kotlin Flow runs sequentially—the upstream producer waits for the downstream collector to finish processing each item before emitting the next one. .buffer(), .conflate(), and BufferOverflow strategies break this sequential lockstep to handle backpressure (when a producer emits faster than a consumer can process).     

=> buffer(capacity = 64,onBufferOverflow = BufferOverflow.SUSPEND)   
// Producer suspends once 64 items are queued     

=> .conflate() , capacity = 1 , BufferOverflow.DROP_OLDEST   
// Overwrites the buffered item with the newest one   

=> BufferOverflow.DROP_LATEST     
Drops the newly arriving item and keeps what's already queued       

• .conflate() lets the collector finish processing its current item before grabbing the newest one.    
• .collectLatest { ... } cancels the currently running collector block immediately whenever a new item arrives, restarting collection with the new value.    


###### flows ->  Flattening Flows
When an upstream emission triggers a new inner Flow (such as making a network call or database query for each emitted item), you end up with a Flow<Flow<T>>. Flattening operators merge those inner flows back into a single Flow<T> using three distinct concurrency strategies:     
.flatMapConcat(), .flatMapMerge(), and .flatMapLatest()     

=>flatMapConcat{...}   
Waits for each inner flow to complete entirely before collecting the next one. It is a shortcut for .map(transform).flattenConcat().  
use = Sequential uploads, ordered database writes, or dependent API calls where strict ordering matters.    

=>.flatMapMerge(concurrency) { ... }   
.flatMapMerge launches inner flows concurrently (up to DEFAULT_CONCURRENCY = 16 by default) and emits their values downstream as soon as any of them produces a result. It is equivalent to .map { ... }.flattenMerge(concurrency)    

=> .flatMapLatest { ... }   
.flatMapLatest cancels any currently running inner flow the instant a new value arrives from the outer flow, immediately switching to the newest inner flow    
use = Reactive UI state driven by user selections—for example, switching selected user IDs, changing filter chips, or typing in a search box     

```kotlin
fun requestFlow(i: Int): Flow<String> = flow {
    emit("$i: First")
    delay(500)
    emit("$i: Second")
}

val outerFlow = (1..3).asFlow().onEach { delay(100) }

outerFlow
    .flatMapConcat { requestFlow(it) }
    .collect { println(it) }
// Output (takes ~1500ms total):
// 1: First
// 1: Second
// 2: First
// 2: Second
// 3: First
// 3: Second


outerFlow
    .flatMapMerge(concurrency  = 5) { requestFlow(it) }
    .collect { println(it) }
// Output (takes ~700ms total):
// 1: First
// 2: First
// 3: First
// 1: Second
// 2: Second
// 3: Second

outerFlow
    .flatMapLatest { requestFlow(it) }
    .collect { println(it) }
// Output (takes ~700ms total):
// 1: First  (cancelled at 200ms when 2 arrives)
// 2: First  (cancelled at 300ms when 3 arrives)
// 3: First
// 3: Second (completes because no new outer item arrives)
```

###### flows -> Combining Multiple Flows

=> merge(f1, f2, ...) (Concurrent Interleaving)    
it collects all input flows concurrently and forwards every emission downstream the moment it arrives. All flows must share a common type      

```kotlin
val numbers = flowOf(1, 2, 3).onEach { delay(100) }       // 1 (100ms), 2 (200ms), 3 (300ms)
val letters = flowOf("A", "B").onEach { delay(250) }     // A (250ms), B (500ms)

merge(numbers, letters) // Resulting type: Flow<Any>
    .collect { println(it) }
// Output:
// 1 (100ms)
// 2 (200ms)
// A (250ms)
// 3 (300ms)
// B (500ms)
```

=> .zip(other) { a, b -> ... } (1-to-1 Pairing)     
.zip waits until both flows have an unprocessed item, pairs them together in order (1st with 1st, 2nd with 2nd), and stops immediately when either flow finishes    
```kotlin
numbers.zip(letters) { num, letter -> "$num$letter" }
    .collect { println(it) }
// Output:
// 1A (at 250ms — 1 waited for A)
// 2B (at 500ms — 2 waited for B)
// (3 is never emitted because `letters` completed after "B")
```
=> .combine(other) { a, b -> ... } (Latest Values Together)    
.combine waits until every source flow has emitted at least one initial value. After that, whenever any flow emits, the lambda runs immediately using the latest cached value from each flow   
```kotlin
numbers.combine(letters) { num, letter -> "$num$letter" }
    .collect { println(it) }
// Output:
// 2A (at 250ms — `numbers` is already at 2 when `letters` emits A)
// 3A (at 300ms — `numbers` emits 3, `letters` is still A)
// 3B (at 500ms — `letters` emits B, `numbers` is still 3)
//combine(flow1, flow2, flow3, ...) { ... }
```
 => combineTransform(f1, f2) { a, b -> ... }   
 combineTransform combines .combine() with .transform(). Instead of returning a single mapped object on every update, you get a FlowCollector receiver so you can call emit() zero, one, or multiple times based on the latest values   
 ```kotlin
combineTransform(numbers, letters) { num, letter ->
    if (num % 2 != 0) {
        emit("Odd match: $num$letter")
        emit("Verified!")
    }
    // Even numbers emit nothing
}
    .collect { println(it) }
// Output:
// Odd match: 3A
// Verified!
// Odd match: 3B
// Verified!
```

###### flows -> StateFlow
Cold Flow:  
• A cold flow is lazy—it does nothing until someone collects it, and every collector starts its own independent execution from the beginning.   
• A cold flow produces data on demand for a single subscriber, so no values are ever emitted or missed when nobody is listening   

Hot Flow:   
• A hot flow is active—it emits values independently of collectors and broadcasts the same stream to multiple subscribers at once.   
• A hot flow produces data regardless of whether anyone is listening, meaning late or absent subscribers can miss emissions unless replay or state caching is configured   

=> .stateIn(..)   
.stateIn() is a terminal-style operator that converts a cold Flow<T> into a hot StateFlow<T>     

```kotlin
// 1. Standard non-suspending overload (most common, e.g., in ViewModels)
fun <T> Flow<T>.stateIn(
    scope: CoroutineScope, //viewModelScope , viewModelScope + Dispatchers.IO
    started: SharingStarted, //Controls when upstream collection starts and stops based on active collectors
    initialValue: T //.value of StateFlow before the upstream flow emits its first item
): StateFlow<T>

// 2. Suspending overload (waits for the FIRST emission before returning)
suspend fun <T> Flow<T>.stateIn(
    scope: CoroutineScope
): StateFlow<T>
```
=> .stateIn(..) SharingStarted     
SharingStarted.Eagerly    
When upstream starts -> Immediately when .stateIn() is called (even with 0 collectors)     
When upstream stops -> Only when scope is cancelled.       
Use Case -> Data synced in the background right away 
```kotlin
class SyncViewModel : ViewModel() {
    // 1.start while property initialization 
    // even before the UI observes `syncState`.
    val syncState: StateFlow<String> = upStreamFlow
        .stateIn(
            scope = viewModelScope + Dispatchers.IO,
            started = SharingStarted.Eagerly,
            initialValue = "Waiting..."
        )

    //2.start and stops using CoroutineScope
    private val syncScope =
        CoroutineScope(viewModelScope.coroutineContext + SupervisorJob() + Dispatchers.IO)
    val syncState: StateFlow<String> = upStreamFlow.stateIn(
        scope = syncScope,
        started = SharingStarted.Eagerly,
        initialValue = "Waiting..."
    )
    fun stopSyncManually() {
        syncScope.cancel() // Triggers "🔴 UPSTREAM STOPPED"
    }

    //3.Delayed start
    val state: StateFlow<String> by lazy {
        myFlow.stateIn(viewModelScope, SharingStarted.Eagerly, "Init")
    }
}

class MyViewModel : ViewModel() {
        private val isStarted = MutableStateFlow(false)

        // Property exists right away, emits "Init", and does NO upstream work yet
        val syncState: StateFlow<String> = isStarted
            .flatMapLatest { started ->
                if (started) myFlow else flowOf("Init")
            }
            .stateIn(viewModelScope, SharingStarted.Eagerly, "Init")

        // Call this whenever you want to start upstream
        fun startSync() {
            isStarted.value = true
        }

        // Call this whenever you want to stop upstream (and you can restart later!)
        fun stopSync() {
            isStarted.value = false
        }
}
```


SharingStarted.Lazily          
When upstream starts -> When the first collector subscribes         
When upstream stops -> Only when scope is cancelled (keeps running even if all collectors leave)          
Use Case ->  initialization that shouldn't restart once loaded
```kotlin
//Lazily startIn starts when first collector subscribes
// If a second collector subscribes later, it immediately gets the cached latest value without restarting
//it stays alive forever until the CoroutineScope is cancelled (even if all collectors leave)
val state by viewModel.syncState.collectAsStateWithLifecycle()

class MyViewModel : ViewModel() {
    private val resetTrigger = MutableSharedFlow<Unit>(replay = 1).apply { tryEmit(Unit) }

    val uiState: StateFlow<String> = resetTrigger
        .flatMapLatest { dataFlow }
        .stateIn(
            scope = viewModelScope + Dispatchers.IO,
            started = SharingStarted.Lazily,
            initialValue = "Loading..."
        )

    // Call this to cancel the current upstream and restart it
    fun restartFlow() {
        resetTrigger.tryEmit(Unit)
    }
}

```

SharingStarted.WhileSubscribed(stopTimeoutMillis, replayExpirationMillis)       
When upstream starts ->   When the first collector subscribes.               
When upstream stops ->  After the last collector leaves + stopTimeoutMillis elapses                   
Use Case -> survives screen rotation without restarting upstream
stopTimeoutMillis (default 0L) -> Grace period before cancelling upstream after subscriber count hits 0. On Android, 5_000L (5 seconds) bridges the gap during Activity recreation on rotation   
replayExpirationMillis (default Long.MAX_VALUE) -> How long after stopping upstream the StateFlow keeps its cached value before resetting back to initialValue. Setting replayExpirationMillis = 0L resets state back to initialValue (e.g., Loading) as soon as upstream stops.   
```kotlin
//1st subscriber is still active , 2nd sub gets cached value and  upstream won't restart 
//1st sub unsubscribed, 2nd sub comes within stopTimeoutMillis , 2nd gets cached value and  upstream won't restart 
//1st sub unsubscribed, 2nd sub comes after stopTimeoutMillis before replayExpirationMillis , 2nd gets cached value until upstream emits new value
//1st sub unsubscribed, 2nd sub comes after stopTimeoutMillis after replayExpirationMillis , 2nd gets init value until upstream emits new value
```
=> StateFlow
StateFlow is a hot, state-holder observable flow that always holds a single latest value, requires an initial value, and replays that latest value to every new collector.     
StateFlow has built in conflation(drop oldest and capacity = 1) and  uses distintUntillChanges    
If you use a normal class instead of a data class in StateFlow, you will run into two major bugs:         
1.either your UI never updates when you mutate properties(as equals check reference in normal class)      
2.your UI re-renders unnecessarily even when nothing changed(new object with same property value)          
collectAsStateWithLifecycle() starts collecting when the lifecycle enters STARTED and automatically stops collecting when the lifecycle falls to STOPPED     

```kotlin
// Default: collects in STARTED & RESUMED, stops in STOPPED
val state by viewModel.uiState.collectAsStateWithLifecycle(
    minActiveState = Lifecycle.State.STARTED
)

// Stricter: collects ONLY when fully focused (RESUMED), stops as soon as a dialog/overlay opens (PAUSED)
val strictState by viewModel.uiState.collectAsStateWithLifecycle(
    minActiveState = Lifecycle.State.RESUMED
)
//Never pass Lifecycle.State.INITIALIZED or DESTROYED—passing anything below CREATED throws an IllegalArgumentException
```

```kotlin
data class UiState(val loading: Boolean = false, val items: List<String> = emptyList())
class CounterViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(UiState())
     val uiState = _uiState.asStateFlow()

    fun updateValues() {
        _uiState.update { currentState ->
            currentState.copy(loading = isLoading)
        }
    }
}

//read
val uiState by viewModel.count.collectAsStateWithLifecycle()

init {
    viewModelScope.launch {
        repoData.collect { value ->
            // Runs on Main thread unless you switch dispatchers
        }
    }
}

//Writing / Updating Values
_count.value = 5 // non-suspend , no Thread-Safe 
_count.emit(5) // suspend , no Thread-Safe 
val res = _count.tryEmit(5) // non-suspend , no Thread-Safe , always return true
_count.update { it + 1 } // non-suspend  , Thread -safe , Atomic CAS loop
```

problems in data class with var  
```kotlin
// ❌ Dangerous: data class with `var`
data class UserState(var name: String)

val state = MutableStateFlow(UserState("Arjun"))

// Later, you mutate `var name` directly:
val current = state.value
current.name = "Rahul"   // Mutates the object already inside `state`!
state.value = current    // ❌ UI NEVER UPDATES!

//Always declare every property in your StateFlow data class as val (and use immutable List, Set, Map instead of MutableList)
//.copy method created new object
```

###### flows -> SharedFlow
SharedFlow is a hot Kotlin coroutine flow designed to broadcast emitted values to multiple active collectors simultaneously. Unlike cold flows (which execute their code block anew for every collector), a SharedFlow shares a single stream of events across all subscribers, making it ideal for one-off UI events in Android development    
no initial value, no conflation  
Configurable Behavior  - >
replay: Number of previously emitted values replayed to new collectors (defaults to 0)   
extraBufferCapacity: Number of values buffered in addition to replay to prevent fast emitters from suspending (defaults to 0)   
onBufferOverflow: Strategy when the buffer is full (SUSPEND, DROP_OLDEST, or DROP_LATEST)   
```kotlin
class EventViewModel : ViewModel() {
    // Private mutable flow for internal emissions
    private val _uiEvents = MutableSharedFlow<String>()
    
    // Public read-only flow for UI observation
    val uiEvents: SharedFlow<String> = _uiEvents.asSharedFlow()

    fun triggerToast(message: String) {
        viewModelScope.launch {
            _uiEvents.emit(message)
        }
    }
}

//reads sharedflow
@Composable
fun EventScreen(viewModel: EventViewModel = viewModel()) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    LaunchedEffect(viewModel.uiEvents, lifecycleOwner) {
        lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) { //collects only if owner is started
            viewModel.uiEvents.collect { message ->
                Toast.makeText(context, message, Toast.LENGTH_SHORT).show()
            }
        }
    }
    // Your UI components (e.g., Button calling viewModel.triggerToast("Hello!"))
}
```

->write or update sharedflow   
suspending emit(value) , If the buffer is full (or if replay = 0 and extraBufferCapacity = 0 with a slow collector), emit() pauses the coroutine until all active collectors are ready to receive the value      

Non-Suspending Emission: tryEmit(value)   
How it works: It attempts to push the value into the buffer immediately without waiting and returns a Boolean (true if successful, false if dropped)   
Crucial Caveat: With default settings (MutableSharedFlow()), there is zero buffer capacity. Calling tryEmit() when a collector is busy—or when there are no active collectors—will fail and return false. To make tryEmit() work reliably, you must add buffer capacity:    

shareIn():  
```kotlin
val sharedData: SharedFlow<List<Item>> = repository.getItemsFlow()
    .shareIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5000),
        replay = 1
    )
```
If you configured MutableSharedFlow(replay = 1) (or higher) and want to wipe the stored history so future collectors don't receive stale events:   
_uiEvents.resetReplayCache()   
Total Buffer Size = replay + extraBufferCapacity    
you can convert between StateFlow and SharedFlow using .shareIn() and .stateIn()    

###### flows -> Channels
Channels in Kotlin Coroutines are hot communication pipelines designed to transfer streams of values between coroutines using a 1-to-1 (unicast) model. Unlike SharedFlow (which broadcasts every event to all active collectors), a Channel acts like a queue: each sent item is delivered to only one receiver, and if no one is listening yet, the channel holds the item until a receiver arrives   
When you call receiveAsFlow(), multiple collectors can subscribe without crashing, but each item is consumed once    
whichever collector receive first , that will collect channel data   
capacity: Int = RENDEZVOUS, // zero , send() suspends until a consumer calls    
onBufferOverflow: BufferOverflow = BufferOverflow.SUSPEND   

->channel.receiveAsFlow()  
Two collectors allowed? yes , Each emitted item goes to only one collector (whoever suspends/reads first)      
->channel.consumeAsFlow()  
Two collectors allowed? No ,  Crashes immediately   
```kotlin
val channel = Channel<Int>()
val flow = channel.receiveAsFlow()

// Collector 1
launch {
    flow.collect { println("Collector 1 got: $it") }
}

// Collector 2
launch {
    flow.collect { println("Collector 2 got: $it") }
}

// Send 1, 2, 3, 4 into the channel
launch {
    for (i in 1..4) channel.send(i)
}
// Output (items are split, NOT duplicated):
// Collector 1 got: 1
// Collector 2 got: 2
// Collector 1 got: 3
// Collector 2 got: 4
```
->Lifecycle of a Channel     
1. Active (Open): Accepting send() and receive() calls normally.    
2. Closed for Send (close() called): No new items can be sent (calling send() throws ClosedSendChannelException), but receivers can still drain all remaining buffered items until it is empty.     
3. Cancelled (cancel() called): Immediately shuts down the channel, wiping all unread buffered items, and throws CancellationException on future operations.      

-> send  
send(element)  , suspend fun  
Must be called inside a coroutine or suspend function. If the channel buffer is full (or if it's a default RENDEZVOUS channel with no waiting receiver), send() suspends the coroutine without blocking the thread until space opens up   

trySend(element)   
Can be called anywhere—even outside a coroutine. It attempts to push the item into the channel immediately and returns a ChannelResult<Unit>. If the buffer is full or the channel is closed, it does not wait; it fails immediatel    

receive() ,  suspend fun
Must be called inside a coroutine. If the channel is currently empty, receive() pauses the coroutine until an item arrives. (Note: Throws ClosedReceiveChannelException if the channel is closed and empty, which is why iterating with for (item in channel) or .receiveAsFlow() is usually preferred).    

tryReceive()
Can be called anywhere. It peeks at the channel right now—if an item is sitting in the buffer, it removes and returns it wrapped in ChannelResult<T>; if empty, it immediately returns a failed result without waiting    

```kotlin
import kotlinx.coroutines.channels.Channel
import kotlinx.coroutines.launch
import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    val channel = Channel<String>(capacity = 1)

    // 1. Non-suspending (immediate)
    println(channel.trySend("A").isSuccess) // true (buffer: 1/1)
    println(channel.trySend("B").isSuccess) // false (full!)
    println(channel.tryReceive().getOrNull()) // "A" (buffer: 0/1)

    // 2. Suspending (waits if full/empty)
    launch {
        channel.send("B") // succeeds immediately
        channel.send("C") // waits until "B" is received
        channel.close()
    }

    println(channel.receive()) // "B"
    println(channel.receive()) // "C"
    println(channel.tryReceive().getOrNull()) // null (empty & closed)
}


class EventViewModel : ViewModel() {
    // BUFFERED ensures events aren't dropped if emitted while UI is recreating
    private val _events = Channel<String>(Channel.BUFFERED)
    val events = _events.receiveAsFlow()
    fun onButtonClick() {
        viewModelScope.launch {
            _events.send("Action Completed!") // Suspending send
            // Or use _events.trySend("Action Completed!") outside a coroutine
        }
    }
}

@Composable
fun EventScreen(viewModel: EventViewModel = viewModel()) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    LaunchedEffect(viewModel.events, lifecycleOwner) {
        lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
            viewModel.events.collect { message ->
                Toast.makeText(context, message, Toast.LENGTH_SHORT).show()
            }
        }
    }
    Button(onClick = { viewModel.onButtonClick() }) {
        Text("Trigger Event")
    }
}
```

Why Channel Still Exists (What Flows Can't Do Cleanly)  

1. Guaranteed single-consumer delivery + buffering (UI effects) 
   • With MutableSharedFlow(replay = 0), an event emitted during rotation/backgrounding is lost.  
   • With MutableSharedFlow(replay = 1), rotation can re-fire the same toast/navigation.  
   • With Channel(Channel.BUFFERED), the event waits in the buffer and is consumed once when the UI returns.  
2. Work queues / load balancing (fan-out)  
   • Suppose 1 producer enqueues 100 upload jobs and 4 worker coroutines process them.  
   • A SharedFlow would make all 4 workers upload all 100 files (duplicate work). A Channel hands each job to one free worker.  
3. Imperative / callback bridging  
   • Non-coroutine callbacks (listeners, queues, producer-consumer handoffs) can push with trySend() directly into a queue without needing a flow builder.   
4. Explicit stream termination   
   • Channel has close() (no more items) and cancel() (drop & stop). StateFlow/SharedFlow are designed to stay open for the lifetime of their scope.     

###### flows -> Callback & Concurrency Bridges
=> callbackFlow{....}  
callbackFlow converts multi-shot, callback-based APIs into cold, lifecycle-aware Kotlin Flows by using an underlying thread-safe Channel to bridge external threads with coroutine collectors     
A standard flow { ... } builder is strictly sequential and enforces context preservation—it throws an IllegalStateException if you call emit() from a different thread or a callback listener    
callbackFlow solves this by giving you a ProducerScope<T>, which acts as both a CoroutineScope and a SendChannel<T>. External callbacks push values into this channel safely from any thread, while downstream collectors consume them sequentially on their own coroutine context      
Cleanup (awaitClose): Suspending the flow until cancellation and unregistering the listener   

```kotlin
fun observeConnectivity(manager: ConnectivityManager): Flow<Boolean> = callbackFlow {
    val callback = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) {
            trySend(true) // Thread-safe, non-suspending push , returns a ChannelResult
            //trySendBlocking(value) //Blocks the calling thread until buffer space opens up
        }
        override fun onLost(network: Network) {
            trySend(false)
        }
    }

    // 1. Register
    manager.registerDefaultNetworkCallback(callback)

    // 2. Suspend and clean up when collector cancels or channel closes
    awaitClose {
        manager.unregisterNetworkCallback(callback)
    }
    // omitting awaitClose throws an exception
}


fun getLegacyUpdates(): Flow<Data> = callbackFlow {
    // Runs on Dispatchers.Main because of flowOn below
    registerOnMainThread(listener)
    awaitClose { unregisterOnMainThread(listener) }
}.flowOn(Dispatchers.Main)
```


=> channelFlow {....}   

channelFlow creates a cold Kotlin Flow that allows multiple coroutines to emit values concurrently by backing the stream with a thread-safe Channel and providing a ProducerScope     


Why channelFlow Exists    

A standard flow { ... } builder is strictly sequential and enforces context preservation:     
• You cannot call launch or async inside flow { ... } to emit values concurrently.       
• You cannot switch dispatchers inside flow { ... } using withContext(Dispatchers.IO) { emit(...) }—doing so throws an IllegalStateException    
```kotlin
fun loadDashboardConcurrently(): Flow<String> = channelFlow {
    // Child Coroutine 1
    launch(Dispatchers.IO) {
        delay(300)
        send("User Profile Loaded")
    }

    // Child Coroutine 2 (runs concurrently with Coroutine 1)
    launch(Dispatchers.Default) {
        delay(100)
        send("Analytics Calculated")
    }
    
    // No awaitClose needed! channelFlow automatically waits for all child coroutines to finish.
}

//mix, channelFlow and awaitClose
fun observeLivePrices(socket: PriceSocket): Flow<Price> = channelFlow {
    // 1. Concurrent coroutine fetches initial DB cache
    launch(Dispatchers.IO) {
        val cached = db.getLastKnownPrice()
        if (cached != null) send(cached)
    }

    // 2. External callback pushes real-time updates
    val listener = PriceListener { livePrice -> trySend(livePrice) }
    socket.register(listener)

    // 3. Keeps channel open for the socket listener even after the DB launch finishes
    awaitClose { socket.unregister(listener) }
}

//Throttling Concurrent Children (Semaphore): If you launch 1,000 coroutines inside a channelFlow, you might overwhelm your network or database. Use a Semaphore to cap active workers while keeping the stream concurrent:
fun processUrlsThrottled(urls: List<String>): Flow<Result> = channelFlow {
    val semaphore = Semaphore(permits = 5) // Max 5 concurrent requests
    urls.forEach { url ->
        launch {
            semaphore.withPermit {
                send(download(url))
            }
        }
    }
}
//in callbackFlow  we can use launch {} but awaitClose is mandatory
```
