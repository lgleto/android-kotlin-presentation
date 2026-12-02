---
marp: true
title: Android Kotlin Development
paginate: true
theme: graph_paper
class: lead
---
### Mobile Games Development
### Mobile Device Programming
Lourenço Gomes
lgomes@ipca.pt
tel:933823779

---

## Materials
- Windows/Mac/Linux computer
- Android Studio
- Git
- Slack

---

# Assessment
### Continuous assessment
- Acquisition of competencies verified in class, through the development of small projects, until the end of classes in December.

### Group work
- Specification — mid-November
- Defence — in the last class in January
---

# Assessment

### Exam
- Closed-book written exam with no computer use
- Defence of the group work or another assignment to be agreed
(if defending the group work is not possible)
### Final grade
- Continuous assessment: FG = CA*50% + GW*50%
- Exam: FG = EXAM*50% + GW*50%


---
# Acquisition of competencies

```
Composable | Functional | Lists | Navigation | REST  | Android  | Gameloop	| Firebase |    Clean 
     UI    | Programming |       |            |  API  |  Room    |       	|          | Architecture

     ✅           ✅          ✅        ✅         ✅       ✅          ✅         ✅           ✅  
```

---

# Syllabus
- Kotlin programming language, fundamental concepts and comparison with other programming languages.
- Fundamental concepts of mobile computing devices, SDKs and Frameworks;
- Mobile Application Development
- Understanding the LifeCycle of Android applications and components
- Game engine development (EDJD)

---

## Syllabus
- Web communication following the REST API architecture.(LESI)
- Storage of structured and unstructured information.
- Understanding the Model-View-ViewModel (MVVM) software architecture pattern;
- Understanding Threads and synchronisation.
- Push notifications.
- Interface development with Android Compose
- Object-oriented programming and functional programming concepts

---

# Kotlin

---

# Hello World
```kotlin
fun main(args: Array<String>) {
    println("Hello World!")
}
```

```kotlin
fun main(args: Array<String>) {
    println("Hello World!")
    println(42)
}
```
---

# Variable declaration
```kotlin
var result : Int
// Explicit declaration
var result = 0
// Implicit declaration
val a: Int = 1  // immediate assignment
val b = 2       // `Int` type is inferred
val c: Int      // Type required when no initializer is provided
c = 3           // deferred assignment
```
---

# VAR or VAL
var  - variable declaration
val  - constant declaration

---

# Null types
```kotlin
var a : Int? = null
a = 5
println(a)
// 5
a = null
var b = 6
b = null 
// compilation error
```
---

# Null safety
```kotlin
val b: String? = "Kotlin"

if (b != null && b.length > 0) {
    print("String of length ${b.length}")
} else {
    print("Empty string")
}

val a = "Kotlin"
val b: String? = null
println(b?.length)
println(a?.length) 
// Unnecessary safe call
```
---
# Null safety
```kotlin
var a : Int? = null
a = 5
a?.let { num ->
    println(num + 5)
    // 10
}

print( a!! + 5)
//10
var a : Int? = null
a = 5
…

a = null
print( a!! + 5)
// Will be raised an exception
```

---
# Elvis operator

When you have a nullable reference b, you can say "if b is not null, use it, otherwise use some non-null value”:

```kotlin
val l: Int = if (b != null) b.length else -1
```

Along with the complete if -expression, this can be expressed with the Elvis operator, written ?:

```kotlin
val l = b?.length ?: -1
```

---
# The !! operator

The third option is for NPE-lovers: the not-null assertion operator (!!) converts any value to a non-null type and throws an exception if the value is null. You can write b!!, and this will return a non-null value of b (for example, a String in our example) or throw an NPE if b is null:

```kotlin
val l = b!!.length
```

Thus, if you want an NPE, you can have it, but you have to ask for it explicitly, and it does not appear out of the blue.

---
# Safe casts

Regular casts may result into a ClassCastException if the object is not of the target type. Another option is to use safe casts that return null if the attempt was not successful:

```kotlin
val aInt: Int? = a as? Int
```

---
# Operators
---
# Assignment Operator
```kotlin
val l = 1L + 3 // Long + Int => Long
val b = 10
var a = 5
a = b
// a is now equal to 10

if (a = b) {
// This is not valid, because x = y does not return a value.
}

a += 1
a -= 1
a *= 10
a /= 10

a ^= 2
```
---
# Arithmetic Operators
```kotlin
1 + 2       // equals 3
5 - 3       // equals 2
2 * 3       // equals 6
10.0 / 2.5  // equals 4.0

"hello, " + "world"  // equals "hello, world"
```

---
# Remainder Operator
```kotlin
9 % 4    // equals 1

//9 = (4 x 2) + 1

-9 % 4   // equals -1

//-9 = (4 x -2) + -1
```

---

# Unary Operator
```kotlin
val three = 3
val minusThree = -three       // minusThree equals -3
val plusThree = -minusThree   // plusThree equals 3, or "minus minus three"

val minusSix = -6

val alsoMinusSix = +minusSix  // alsoMinusSix equals -6

//Compound Assignment Operators
var a = 1
a += 2
// a is now equal to 3
```

---

# Comparison Operators

```kotlin
1 == 1   // true because 1 is equal to 1
2 != 1   // true because 2 is not equal to 1
2 > 1    // true because 2 is greater than 1
1 < 2    // true because 1 is less than 2
1 >= 1   // true because 1 is greater than or equal to 1
2 <= 1   // false because 2 is not less than or equal to 1

val name = "world"
if (name == "world") {
    print("hello, world")
} else {
    print("I'm sorry ${name}, but I don't recognize you")
}
```

---

# Ternary Conditional Operator
```kotlin
if (question) {
    answer1
} else {
    answer2
}

val contentHeight = 40
val hasHeader = true
val rowHeight = contentHeight + (if (hasHeader)  50 else 20)
// rowHeight is equal to 90
```

---

# Range Operators
```kotlin
for (index in 1 .. 5) {
    print("$index times 5 is ${index * 5}")
}
// 1 times 5 is 5
// 2 times 5 is 10
// 3 times 5 is 15
// 4 times 5 is 20
// 5 times 5 is 25
```
Range instantiation and range checks:
```kotlin
a..b, x in a..b, x !in a..b
```

---

# Combining Logical Operators
```kotlin
if ((enteredDoorCode && passedRetinaScan) || hasDoorKey || knowsOverridePassword){
    print("Welcome!")
} else {
    print("ACCESS DENIED")
}
```

---
# Control Flow
---

# For-In Loops
```kotlin
for (index in 1..5) {
    println("${index} times 5 is ${index * 5}")
}
// 1 times 5 is 5
// 2 times 5 is 10
// 3 times 5 is 15
// 4 times 5 is 20
// 5 times 5 is 25

val base = 3
val power = 10
var answer = 1
for (i in 1..power) {
    answer *= base
}
println("${base} to the power of ${power} is ${answer}")
```
---
# For-In Loops
```kotlin
var names = arrayListOf<String>("Anna", "Alex", "Brian", "Jack")
for (name in names) {
    println("Hello, ${name}!")
}

// Hello, Anna!
// Hello, Alex!
// Hello, Brian!
// Hello, Jack!
```
---
# While Loops
```kotlin
while (condition) {
    statements
}
```
---
# While Loops
```kotlin
val finalSquare = 25
var board = intArrayOf(finalSquare +1)

var square = 0
var diceRoll = 0
while (square < finalSquare) {
    // roll the dice
    diceRoll += 1
    if (diceRoll == 7){ diceRoll = 1 }
    // move by the rolled amount
    square += diceRoll
    if (square < board.count) {
        // if we're still on the board, move up or down for a snake or a ladder
        square += board[square]
    }
}
println("Game over!")
```
---
# do-while
```kotlin
do {
    statements
} while (condition)
```
---
# when (switch)
```kotlin
when (some_value_to_consider) {
    value 1 -> respond to value 1
    value 2,
    value 3 -> respond to value 2 or 3
    else -> otherwise, do something else
}

val someCharacter: Char = 'z'
when (someCharacter) {
    'a' -> println("The first letter of the alphabet")
    'z' -> println("The last letter of the alphabet")
    else -> print("Some other character")
}
```
---
# When
```kotlin
val someCharacter: Char = 'a'
when (someCharacter) {
    'a',
    'A' -> println("letter of the alphabet")
    else -> println("not a letter")
}

when (x) {
    0, 1 -> print("x == 0 or x == 1")
    else -> print("otherwise")
}
```

---

# when
```kotlin
when (x) {
    in 1..10 -> print("x is in the range")
    in validNumbers -> print("x is valid")
    !in 10..20 -> print("x is outside the range")
    else -> print("none of the above")
}
```
---

# when
```kotlin
fun hasPrefix(x: Any) = when(x) {
    is String -> x.startsWith("prefix")
    else -> false
}

when {
    x.isOdd() -> print("x is odd")
    x.isEven() -> print("y is even")
    else -> print("x+y is odd")
}
```

---

# continue
```kotlin
var puzzleInput = "great minds think alike"
var puzzleOutput = ""
val charactersToRemove = arrayListOf<Char>('a', 'e', 'i', 'o', 'u', ' ')
for (character in puzzleInput.toCharArray()) {
    if (charactersToRemove.contains(character)) {
        continue
    } else {
        puzzleOutput += character
    }
}
println(puzzleOutput)

// Prints "grtmndsthnklk"
```
---

# break
```kotlin
var puzzleInput = "great minds think alike"
var puzzleOutput = ""
val charactersToRemove = arrayListOf<Char>('a', 'e', 'i', 'o', 'u', ' ')
for (character in puzzleInput.toCharArray()) {
    if (charactersToRemove.contains(character)) {
        break
    } else {
        puzzleOutput += character
    }
}
println(puzzleOutput)

// Prints "gr"
```

---
# Collection Types
Arrays, Sets, Maps

---

# Arrays
```kotlin
var someInts = arrayListOf<Int>()
println("someInts is of type [Int] with ${someInts.size} items.")
// Prints "someInts is of type [Int] with 0 items.

someInts.add(3)
// someInts now contains 1 value of type Int
// someInts = arrayListOf<Int>()
// someInts is now an empty array, but is still of type [Int]

var threeDoubles = DoubleArray(3)
// threeDoubles is of type [Double], and equals [0.0, 0.0, 0.0]

var anotherThreeDoubles = DoubleArray(3) { 2.5 }
// anotherThreeDoubles is of type [Double], and equals [2.5, 2.5, 2.5]

var sixDoubles = threeDoubles + anotherThreeDoubles
// sixDoubles is inferred as [Double], and equals [0.0, 0.0, 0.0, 2.5, 2.5, 2.5]

for ( element in sixDoubles) {
    println(element)
}
```

---

# Arrays
```kotlin
var shoppingList  = arrayListOf<String>("Eggs", "Milk")
// shoppingList has been initialized with two initial items

print("The shopping list contains ${shoppingList.size} items.")
// Prints "The shopping list contains 2 items."

if (shoppingList.isEmpty()) {
    print("The shopping list is empty.")
} else {
    print("The shopping list is not empty.")
}
// Prints "The shopping list is not empty."

shoppingList.add("Flour")
// shoppingList now contains 3 items, and someone is making pancakes
```

---

# Arrays
```kotlin
var shoppingList  = arrayListOf<String>("Eggs", "Milk")
// shoppingList has been initialized with two initial items

println("The shopping list contains ${shoppingList.size} items.")
// Prints "The shopping list contains 2 items."

if (shoppingList.isEmpty()) {
    println("The shopping list is empty.")
} else {
    println("The shopping list is not empty.")
}
// Prints "The shopping list is not empty."

shoppingList.add("Flour")
// shoppingList now contains 3 items, and someone is making pancakes

shoppingList[0] = "Six eggs"
// the first item in the list is now equal to "Six eggs" rather than "Eggs"

shoppingList.add(0, "Maple Syrup")
shoppingList.add(0, "Honey")

shoppingList[1] = "Apples"
// shoppingList now contains 7 items
// "Maple Syrup" is now the first item in the list

for ( product in shoppingList) {
    println(product)
}
```

---

# Sets
```kotlin
var shoppingList  = setOf<String>("Eggs", "Milk")
// shoppingList has been initialized with two initial items

println("The shopping list contains ${shoppingList.size} items.")
// Prints "The shopping list contains 2 items."

if (shoppingList.isEmpty()) {
    println("The shopping list is empty.")
} else {
    println("The shopping list is not empty.")
}
// Prints "The shopping list is not empty."

shoppingList = shoppingList.plus("Flour")
// shoppingList now contains 3 items, and someone is making pancakes

shoppingList = shoppingList.plus("Apples")
shoppingList = shoppingList.plus( "Maple Syrup")
shoppingList = shoppingList.plus( "Honey")

shoppingList = shoppingList.plus("Apples")
// shoppingList now contains 7 items
// "Maple Syrup" is now the first item in the list

for ( product in shoppingList) {
    println(product)
}
```

---

# Set Operations
```kotlin
val oddDigits  = setOf(1, 3, 5, 7, 9)
val evenDigits  = setOf(0, 2, 4, 6, 8)
val singleDigitPrimeNumbers = setOf(2, 3, 5, 7)

var result = oddDigits.union(evenDigits).sorted()
// [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
for (n in result) print("$n ,")

result = oddDigits.intersect(singleDigitPrimeNumbers).sorted()
// []
println("intersect")
for (n in result) print("$n ,")
```

---

# Maps
```kotlin
val numbersMap = mapOf("one" to 1, "two" to 2, "three" to 3)
println(numbersMap.get("one"))
println(numbersMap["one"])
println(numbersMap.getOrDefault("four", 10))
println(numbersMap["five"])       // null
//numbersMap.getValue("six")      // exception!

val translationMapPT = mapOf(
    "hello" to "olá", 
    "Good Morning" to "Bom dia", 
    "Good bye" to "Adeus")
val translationMapES = mapOf(
    "hello" to "hola", 
    "Good Morning" to "Buenos días", 
    "Good bye" to "Hasta la vista")

println(translationMapPT["Good bye"])
println(translationMapES["Good bye"])
```

---

# Maps
```kotlin
val numbersMap = mapOf(
    "one" to 1, 
    "two" to 2, 
    "three" to 3)
println(numbersMap.keys)
println(numbersMap.values)
```

---

# Maps
```kotlin
val numbersMap = mapOf("one" to 1, "two" to 2, "three" to 3)
println(numbersMap + Pair("four", 4))
println(numbersMap + Pair("one", 10))
println(numbersMap + mapOf("five" to 5, "one" to 11))

val numbersMap = mapOf("one" to 1, "two" to 2, "three" to 3)
println(numbersMap - "one")
println(numbersMap - listOf("two", "four"))
```

---

# Maps
```kotlin
val numbersMap = mutableMapOf("one" to 1, "two" to 2)
numbersMap.put("three", 3)
println(numbersMap)
```

---
# Functions

---

# Functions
```kotlin
fun greet(person: String) : String {
val greeting = "Hello, " + person + "!"
    return greeting
}

println(greet( "Anna"))
// Prints "Hello, Anna!"
println(greet( "Brian"))
// Prints "Hello, Brian!"
```

---

# Function
Argument, Labels, and Parameter Names
```kotlin
fun someFunction(firstParameterName: Int, secondParameterName: Int) {
    // In the function body, firstParameterName and secondParameterName
    // refer to the argument values for the first and second parameters.
}
someFunction( 1,  2)
```

---

# Functions
Default Parameter Values
```kotlin
println(greet( ))
// Prints "Hello, John!"
println(greet( "Brian"))
// Prints "Hello, Brian!"

fun greet(person : String = "John") : String {
    val greeting = "Hello, " + person + "!"
    return greeting
}
```

---

# Function

```kotlin
var greet : (String)->String = { person ->
    val greeting = "Hello, " + person + "!"
    greeting
}

fun greet(person : String = "John") : String {
    val greeting = "Hello, " + person + "!"
    return greeting
}
```

---

# Functions multiple parts
```kotlin
fun main(args: Array<String>) {
    greetAllv2(arrayListOf<String>("António", "Joaquim"))
    greetAll("Ana", "Joana")
}

fun greetAll(vararg strings: String) {
    for ( string in strings){
        println("Hello $string!")
    }
}

fun greetAllv2( strings: ArrayList<String>) {
    for ( string in strings){
        println("Hello $string!")
    }
}
```

---

# Functional Programming

- Functions are **values** — they can be stored, passed and returned
- **Pure functions** — same input, same output, no side effects
- **Higher-order functions** — take or return other functions
- **Immutability** — prefer `val` and new values instead of mutating state

---

# Calculator — the example

Calculator app in **Jetpack Compose**:

- `CalculatorBrain` — operation logic
- `CalculatorView` — interface and screen state
- `CalculatorButton` — reusable button that takes a callback function

```kotlin
enum class Operation(op: String) {
    ADD("+"), SUBTRACT("-"), MULTIPLY("×"), DIVIDE("÷"),
    EQUAL("="), SQRT("√"), PERCENTAGE("%"),
    CLEAR("AC"), CLEAR_ENTRY("C")
}
```

---

# CalculatorBrain — imperative approach

```kotlin
fun doOperation(newOperand: Double, newOperation: Operation) {
    var result = newOperand
    when (operation) {
        Operation.ADD      -> result = operand + newOperand
        Operation.SUBTRACT -> result = operand - newOperand
        Operation.MULTIPLY -> result = operand * newOperand
        Operation.DIVIDE   -> result = operand / newOperand
        else -> {}
    }
    operation = newOperation
    operand = result
}
```

It works, but each operation is **duplicated** in `when` — hard to test and extend.

---

# Pure functions

A pure function depends only on its arguments and **does not change external state**:

```kotlin
fun add(a: Double, b: Double): Double = a + b
fun subtract(a: Double, b: Double): Double = a - b
fun multiply(a: Double, b: Double): Double = a * b
fun divide(a: Double, b: Double): Double = a / b
fun sqrt(a: Double): Double = kotlin.math.sqrt(a)
fun percentage(a: Double): Double = a / 100

println(add(2.0, 3.0))        // always 5.0
println(sqrt(16.0))           // always 4.0
```

Easy to test: `assert(add(2.0, 3.0) == 5.0)`.

---

# Operations as functions

Instead of `when`, we store operations in a **map of functions**:

```kotlin
typealias BinaryOp = (Double, Double) -> Double
typealias UnaryOp = (Double) -> Double

val binaryOperations = mapOf(
    Operation.ADD      to { a, b -> a + b },
    Operation.SUBTRACT to { a, b -> a - b },
    Operation.MULTIPLY to { a, b -> a * b },
    Operation.DIVIDE   to { a, b -> a / b },
)

val unaryOperations = mapOf(
    Operation.SQRT       to { kotlin.math.sqrt(it) },
    Operation.PERCENTAGE to { it / 100 },
)

fun applyBinary(a: Double, b: Double, op: Operation): Double =
    binaryOperations[op]?.invoke(a, b) ?: b
```

Adding `^` (power) = one line in the map.

---

# CalculatorBrain — functional approach

```kotlin
fun doOperation(newOperand: Double, newOperation: Operation) {
    val result = operation?.let { op ->
        applyBinary(operand, newOperand, op)
    } ?: newOperand

    operation = newOperation
    operand = result
}

fun unaryOperation(newOperand: Double, newOperation: Operation) {
  operand = unaryOperations[newOperation]?.invoke(newOperand)
      ?: binaryOperations[operation]?.invoke(operand, newOperand)
      ?: newOperand
}
```

Calculation logic stays **separate** from state management.

---

# Enumerations
```kotlin
enum class Direction {
    NORTH, SOUTH, WEST, EAST
}
```

```kotlin
enum class Color(val rgb: Int) {
    RED(0xFF0000),
    GREEN(0x00FF00),
    BLUE(0x0000FF)
}
```

---
# Enumerations

```kotlin
fun main(args: Array<String>) {

    val dir :Direction = Direction.NORTH

    when(dir) {
        Direction.NORTH -> {
            print("Where are we!")
        }
        Direction.SOUTH -> {
            print("Mauritania!")
        }
        Direction.WEST -> {
            print("Spanish!")
        }
        Direction.EAST -> {
            print("Sea!")
        }
    }
}
```
---
# Classes and Data Classes

---

# Classes
```kotlin
class SomeClass {
// class definition goes here
}
```

---
# Object Oriented Programming

#### Car 🚗
- Properties
    - Velocity
    - Number of wheels
    - Color
    - Cabin Temperature

- Features or Methods
    - Accelerate
    - Brake
    - Turn On

---

# Object Oriented Programming
```kotlin
class Car {

    // properties
    var velocity : Float = 0f
    var wheelsNumber : Int = 0
    var color : Color = Color.BLUE
    var cabinTemperature : Float = 0f
    var isMotorRunning : Boolean = false

    constructor ( wheels : Int, color : Color )  {
        wheelsNumber = wheels
        this.color = color
    }

    // functionality or methods
    fun accelerate  () { velocity += 5 }
    fun brake       () { velocity -= 10 }
    fun turnOn      () { isMotorRunning = true }
    fun turnOff     () { isMotorRunning = false }
}

```
---

# Class/object
```kotlin
var myCar : Car = Car(4, Color.RED)
var mySecondCar : Car = Car(4,  Color.GREEN)

myCar.accelerate()
myCar.accelerate()
println("My car is running at ${myCar.velocity} Km/h")

mySecondCar.accelerate()
println("My second car is running at ${mySecondCar.velocity} Km/h")
```

---

# inheritance
```kotlin
            Vehicle
               |
Car --- Plane --- Boat --- Moto
 🚗       🛩        |        🏍
                _________
               |         |
            Rowing      Motor
            Boat        Boat
             🚣           🚤
```

---
# inheritance
```kotlin

abstract class Vehicle {

    // properties
    var velocity : Float = 0f
    var model : String = ""

    constructor(model:String){
        this.model = model
        println("New vehicle was created with name $model")
    }

    // functionality or methods
    abstract fun accelerate ()
    abstract fun brake ()

    open fun showState(){
        println("The $model is running at $velocity Km/h")
    }
}
```

---
# inheritance
```kotlin
class Boat : Vehicle {

    constructor(model: String) : super(model)

    override fun accelerate() {
        velocity += 2
    }

    override fun brake() {
        velocity -= 1
    }

    override fun showState() {
        println("The Boat $model is running at $velocity Miles/h")
    }
}
```

---
# inheritance
```kotlin

class Car : Vehicle {

    // properties
    var wheelsNumber : Int = 0
    var cabinTemperature : Float = 0f

    constructor ( wheels : Int, model : String ) : super(model) {
        wheelsNumber = wheels
    }

    // functionality or methods
    override fun accelerate () {
        velocity += 5
    }

    override fun brake() {
        velocity -= 10
    }

}
```

---
# Access modifiers

***private*** means visible inside this class only (including all its members).
***protected*** is the same as private but is also visible in subclasses.
***internal*** means that any client inside this module who sees the declaring class sees its internal members.
***public*** means that any client who sees the declaring class sees its public members.

---

# Access modifiers
```kotlin
abstract class Vehicle {

    // properties
    protected var velocity : Float = 0f
    private var model : String = ""

    constructor(model:String){
        this.model = model
        hello()
    }

    // functionality or methods
    abstract fun accelerate ()
    abstract fun brake ()

    open fun showState(){
        println("The $model is running at $velocity Km/h")
    }

    private fun hello(){
        println("New vehicle was created with name $model")
    }
}
```

---
# abstract
You can use abstract to declare a class if some method is abstract or it inherits from an abstract class
An abstract class cannot be instantiated (you cannot create objects of an abstract class). However, you can inherit subclasses from them.

---
# override, open
You can override a function if it's declared as abstract or open in the parent class

---

# Encapsulation
```kotlin
private var _cabinTemperature : Float = 0.0f

var cabinTemperature : Float

get() {
    println("Someone is looking for the temperature in the cabin")
    return _cabinTemperature
}

set(value) {
    _cabinTemperature = value
    if (_cabinTemperature > 30) {
        _cabinTemperature = 30f
    }else if (_cabinTemperature < 15){
        _cabinTemperature = 15f
    }
}
```

---

# Initialization
```kotlin
var mySecondCar : Car = Car(4,  "Citroen")
vehicles.add(mySecondCar)
mySecondCar.cabinTemperature = 100f
println("Cabin temperature = ${mySecondCar.cabinTemperature}")
```

---

# Initialization
```kotlin
var vehicles = arrayListOf<Vehicle>()

vehicles.add(Car(4, "BMW"))
vehicles.add(Boat("Lamborghini"))
vehicles.add(Moto(2,"Kawasaki"))

for ( vehicle in vehicles){
    vehicle.accelerate()
}

for (vehicle in vehicles){
    vehicle.showState()
}
```

---

# Interface
It's like a class with only method signatures
```kotlin
interface Wheels {
    fun checkNumberOfWheels ()
}
```

---

# Interface
```kotlin
class Moto : Vehicle, Wheels {

    var wheelsNumber : Int = 0

    constructor(wheelsNumber : Int, model: String) : super(model) {
        this.wheelsNumber = wheelsNumber
    }

    override fun accelerate () { velocity += 8 }
    override fun brake      () { velocity -= 1 }
    override fun checkNumberOfWheels() {
        println("This moto has $wheelsNumber wheels.")
    }
}
```

---
# Interface

```kotlin
for (vehicle in vehicles){
    vehicle.showState()
    if (vehicle is Wheels) {
        vehicle.checkNumberOfWheels()
    }
}
```

---

# Data Class
```kotlin
data class Person(val name: String, var age: Int)
```

---

# Object

```kotlin
object Test {
    private var a: Int = 0
    var b: Int = 1
    fun makeMe12(): Int {
        a = 12
        return a
    }
}

fun main(args: Array<String>) {
    val result: Int
    result = Test.makeMe12()
    println("b = ${Test.b}")
    println("result = $result")
}
```

---

# Companion object
```kotlin
class Car : Vehicle, Wheels {

// ….

    companion object{
        val FUEL_PRICE = 1.42f
        fun pricePerKm(kilometer : Float) : Float{
            return kilometer * FUEL_PRICE
        }
    }

}
println("50K costs ${Car.pricePerKm(50.0f)}€")
```

---

# extensions
```kotlin
fun Date.longDateString() : String  {
    val format = SimpleDateFormat("EEEE, dd MMMM yyyy - hh:mm:ss", Locale.getDefault())
    return format.format(this)
}

fun main(args: Array<String>) {
    val date = Date()
    println(date.longDateString())
}
```

---
# Scope Functions

---

# let
```kotlin
Person("Alice", 20, "Amsterdam").let {
    println(it)
    it.moveTo("London")
    it.incrementAge()
    println(it)
}
```

---

# let
```kotlin
    val str: String? = "Hello"
    //processNonNullString(str)       // compilation error: str can be null
    str?.let {
        println("let() called on $it")
        processNonNullString(it)      // OK: 'it' is not null inside '?.let { }'
        it.length
    }
```

---

# this or it
```kotlin
fun main() {
    val str = "Hello"
    // this
    str.run {   
    println("The receiver string length: $length")
    //println("The receiver string length: ${this.length}") // does the same
}

    // it
    str.let {
        println("The receiver string's length is ${it.length}")
    }
}
```

---

# With
```kotlin
val numbers = mutableListOf("one", "two", "three")
val firstAndLast = with(numbers) {
    "The first element is ${first()}," +
    " the last element is ${last()}"
}
println(firstAndLast)
```

---

# apply
```kotlin
val adam = Person("Adam").apply {
    age = 32
    city = "London"
}
println(adam)
```

---

# let and run
```kotlin
var str : String? =  null

str?.let {
    println("let() called on $it")
    processNonNullString(it)
    it.length
}?: run {
        str = "hello"
}
```

---

# Delegation
```kotlin
class Example {
    var p: String by Delegate()
}
import kotlin.reflect.KProperty

class Delegate {
    operator fun getValue(thisRef: Any?, property: KProperty<*>): String {
        return "$thisRef, thank you for delegating '${property.name}' to me!"
    }
    
    operator fun setValue(thisRef: Any?, property: KProperty<*>, value: String) {
        println("$value has been assigned to '${property.name}' in $thisRef.")
    }
}
```

---
# Android Introduction
Application Fundamentals

---
# Goal
Understand applications and their components
Concepts:
- activity,
- service,
- broadcast receiver,
- content provider,
- intent,
- Android Manifest

---
# Android OS Structure
![Android OS Structure](resources/architecture.jpg)

---
# **[Android App Life Cycle ](https://developer.android.com/guide/components/activities/activity-lifecycle)** 

![Android App Life Cycle](resources/activity_lifecycle.png)

---
# Applications
- Written in Java (it’s possible to write native code – will not cover that here)
- Good separation (and corresponding security) from other applications:
-- Each application runs in its own process
-- Each process has its own separate VM
-- Each application is assigned a unique Linux user ID – by default files of that application are only visible to that application (can be explicitly exported)

---
# Application Components
- Activities – visual user interface focused on a single thing a user can do
- Services – no visual interface – they run in the background
- Broadcast Receivers – receive and react to broadcast announcements
- Content Providers – allow data exchange between applications

---
# Activities
- Basic component of most applications
- Most applications have several activities that start each other as needed
- Each is implemented as a subclass of the base Activity class

---
# Activities – The View
- Each activity has a default window to draw in (although it may prompt for dialogs or notifications)
- The content of the window is a view or a group of views (derived from View or ViewGroup)
- Example of views: buttons, text fields, scroll bars, menu items, check boxes, etc.
- View(Group) made visible via Activity.setContentView() method.

---

# Services
Does not have a visual interface
Runs in the background indefinitely
Examples
Network Downloads
Playing Music
TCP/UDP Server
You can bind to an existing service and control its operation

---

# Broadcast Receivers
Receive and react to broadcast announcements
Extend the class BroadcastReceiver
Examples of broadcasts:
Low battery, power connected, shutdown, timezone changed, etc.
Other applications can initiate broadcasts

---
# Content Providers
Makes some of the application data available to other applications
It’s the only way to transfer data between applications in Android (no shared files, shared memory, pipes, etc.)
Extends the class ContentProvider;
Other applications use a ContentResolver object to access the data provided via a ContentProvider

---
# Android Manifest
Its main purpose in life is to declare the components to the system
```xml
<?xml version="1.0" encoding="utf-8"?>
    <manifest . . . >
        <application . . . >
           <activity android:name="com.example.project.FreneticActivity"
                       android:icon="@drawable/small_pic.png"
                       android:label="@string/freneticLabel" 
                       . . .  >
             </activity>
             . . .    
     </application>
</manifest>

```
---
# Hello World Android

Three ways to show **"Hello World!"** on an Activity screen:

1. **Kotlin only** — create `View`s in code (`TextView`, `LinearLayout`)
2. **XML** — define the layout in an `.xml` file and inflate with `setContentView`
3. **Compose** — declarative UI with `@Composable` functions

In all cases, the Activity is declared in **AndroidManifest.xml**.

---

# Hello World — Kotlin only (Views)

The UI is built **programmatically** — without XML files:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val textView = TextView(this).apply {
            text = "Hello World!"
            textSize = 24f
            gravity = Gravity.CENTER
        }

        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            layoutParams = ViewGroup.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT,
                ViewGroup.LayoutParams.MATCH_PARENT
            )
            addView(textView)
        }

        setContentView(layout)   // attaches the View to the system window
    }
}
```

---

# Hello World — Kotlin only (Views)

Flow:

```
MainActivity.onCreate()
       ↓
  TextView + LinearLayout   (View objects in Kotlin)
       ↓
  setContentView(layout)    (Android draws into the window)
       ↓
  Screen: "Hello World!"
```

- `TextView` ≈ text label
- `LinearLayout` ≈ container that stacks Views
- `setContentView()` associates the View hierarchy with the Activity **window**

---

# Hello World — XML (layout)

File `res/layout/activity_main.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <TextView
        android:id="@+id/textViewHello"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        android:textSize="24sp"
        android:textStyle="bold" />

</LinearLayout>
```

The UI stays **separate** from Kotlin code — easier to edit visually in Android Studio.

---

# Hello World — XML (Activity)

The Activity **inflates** the XML layout and shows it on screen:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val textView = findViewById<TextView>(R.id.textViewHello)
        textView.text = "Hello World!"   // optional — already set in XML
    }
}
```

`R.layout.activity_main` is generated automatically from the XML file in `res/layout/`.

---

# Hello World — Compose

**Declarative** UI — we describe the screen as Kotlin functions:

```kotlin
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                Surface(
                    modifier = Modifier.fillMaxSize(),
                    color = MaterialTheme.colorScheme.background
                ) {
                    Text(
                        text = "Hello World!",
                        modifier = Modifier.fillMaxSize()
                            .wrapContentSize(Alignment.Center),
                        style = MaterialTheme.typography.headlineLarge
                    )
                }
            }
        }
    }
}
```

`setContent { }` replaces `setContentView()` — it does not use `TextView` or XML.

---

# Hello World — Compose (minimal)

Simplest version — a single Composable:

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            Text("Hello World!")
        }
    }
}
```

For real apps, wrap in `MaterialTheme` for colours, typography and Material Design style.

---

# Hello World — comparison

| | Kotlin only (Views) | XML | Compose |
|--|-------------------|-----|---------|
| UI defined in | Kotlin code | `.xml` file | `@Composable` functions |
| Show on screen | `setContentView(view)` | `setContentView(R.layout...)` | `setContent { }` |
| Text | `TextView` | `<TextView>` | `Text()` |
| Activity base | `AppCompatActivity` | `AppCompatActivity` | `ComponentActivity` |
| Approach | imperative | declarative (layout) | declarative (Kotlin) |

---

# Activities — button interaction

XML example with a **button** that changes the text on click:

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val textView = findViewById<TextView>(R.id.textViewHelloWorld)
        val button = findViewById<Button>(R.id.buttonTranslate)
        button.setOnClickListener {
            textView.text = Date().timeString()
        }
    }
}
```

---
# Activities – XML View
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/textViewHelloWorld"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        android:textSize="24sp"
        android:textStyle="bold"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <Button
        android:id="@+id/buttonTranslate"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="Traduzir"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@+id/textViewHelloWorld" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

---
# Intents
An intent is an abstract description of an operation to be performed. It can be used with startActivity to launch an Activity, broadcastIntent to send it to any interested BroadcastReceiver components, and startService(Intent) or bindService(Intent, ServiceConnection, int) to communicate with a background Service.

---

# Intent example
```kotlin
val intentShare = Intent(Intent.ACTION_SEND)
intentShare.setType("text/plain")
intentShare.putExtra(Intent.EXTRA_SUBJECT,title)
intentShare.putExtra(Intent.EXTRA_TEXT,"http://www.google.com")
startActivity(Intent.createChooser(intentShare,"Partilhar"))
```

---

# Intent example
```kotlin
val callIntent = Intent(Intent.ACTION_CALL)
callIntent.data = Uri.parse("tel:" + "+351800253333")
startActivity(callIntent)
```

---

# Intents
// First  activity

```kotlin
val resultLauncher = registerForActivityResult(ActivityResultContracts.StartActivityForResult()) {
    if (it.resultCode == Activity.RESULT_OK) {
        val data = it.data
        data?.let {
            val qtd = it.extras?.getInt(ProductDetailActivity DATA_QTD)
            val productName = it.extras?.getString(ProductDetailActivity.   DATA_NAME)
            println("Product:${qtd} ${productName}")
            (...)
        }
    }
}

val intent = Intent(this@MainActivity, ProductDetailActivity::class.java)
intent.putExtra(ProductDetailActivity.DATA_QTD, productList[position].qtd)
intent.putExtra(ProductDetailActivity.DATA_NAME, productList[position].name)
intent.putExtra(ProductDetailActivity.DATA_POSITION, position)
resultLauncher.launch(intent)
```

---

# Intents
// Second activity

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    (...)
    intent.extras?.let {
        position = it.getInt(DATA_POSITION, -1)
        qtd = it.getInt(DATA_QTD)
        val name = it.getString(DATA_NAME)
    }
}

(...)
val intent = Intent()
intent.putExtra(DATA_QTD, qtd)
intent.putExtra(DATA_NAME , binding.editTextProductName.text.toString())
intent.putExtra(DATA_POSITION ,position)
setResult(Activity.RESULT_OK, intent)
finish()
(...)


```

---

# BroadcastReceivers
```kotlin
<receiver android:name="esrg.digitalsignage.standbyplayer.services.WifiReceiver" >
    <intent-filter>
        <action android:name="android.net.wifi.WIFI_STATE_CHANGED" />
    </intent-filter>
</receiver>
```
---

# BroadcastReceiver
```kotlin
fun sendBroadcastNotification(
    context: Context,
    title: String?,
    body: String?,
    type: String?) {
    val intent = Intent(BROADCAST_NOTIFICATION)
    intent.putExtra(TITLE, title)
    intent.putExtra(BODY, body)
    intent.putExtra(TYPE_NOTIFICATION, type)
    context.sendBroadcast(intent)
}
```

---

# BroadcastReceiver
```kotlin
private var notificationReceiver: NotificationReceiver? = null

internal inner class NotificationReceiver : BroadcastReceiver() {
    
    override fun onReceive(context: Context, intent: Intent) {
        val title = intent.getStringExtra(FirebaseMessaging.TITLE)
        val body = intent.getStringExtra(FirebaseMessaging.BODY)
        val action = intent.getStringExtra(FirebaseMessaging.TYPE_NOTIFICATION)
        …
    }
}
```

---

# BroadcastReceiver
```kotlin
override fun onResume() {
    super.onResume()
    if (notificationReceiver == null) {
        notificationReceiver = NotificationReceiver()
        this.registerReceiver(
            notificationReceiver,
            IntentFilter(FirebaseMessaging.BROADCAST_NOTIFICATION)
        )
        notificationReceiverActive = true
    }
}

override fun onPause() {
    super.onPause()
    if (notificationReceiver != null) {
        this.unregisterReceiver(notificationReceiver)
        notificationReceiver = null
        notificationReceiverActive = false
    }
}
```

---
# Services
```xml
<manifest ... >
  ...
  <application ... >
      <service android:name=".ExampleService" />
      ...
  </application>
</manifest>
```
---

# Services
```kotlin
class HelloService : Service() {

    private var serviceLooper: Looper? = null
    private var serviceHandler: ServiceHandler? = null
    private inner class ServiceHandler(looper: Looper) : Handler(looper) {

        override fun handleMessage(msg: Message) {
            try {
                Thread.sleep(5000)
            } catch (e: InterruptedException) {
                Thread.currentThread().interrupt()
            }
            stopSelf(msg.arg1)
        }
    }

    override fun onCreate() {
        HandlerThread("ServiceStartArguments", Process.THREAD_PRIORITY_BACKGROUND).apply {
            start()
            serviceLooper = looper
            serviceHandler = ServiceHandler(looper)
        }
    }

    override fun onStartCommand(intent: Intent, flags: Int, startId: Int): Int {
        Toast.makeText(this, "service starting", Toast.LENGTH_SHORT).show()
        serviceHandler?.obtainMessage()?.also { msg ->
            msg.arg1 = startId
            serviceHandler?.sendMessage(msg)
        }
        return START_STICKY
    }

    override fun onDestroy() {
        Toast.makeText(this, "service done", Toast.LENGTH_SHORT).show()
    }
}
```

---

# Services
```kotlin
    Intent(this, HelloService::class.java).also { intent ->
        startService(intent)
    }
```
---
# Higher-order functions

A higher-order function takes or returns another function.

`CalculatorButton` does not know what happens on press — it only **invokes** the callback:

```kotlin
@Composable
fun CalculatorButton(
    label: String,
    isOperation: Boolean = false,
    onNumPressed: (String) -> Unit    // function received as a parameter
) {
    Button(onClick = { onNumPressed(label) }) {
        Text(label)
    }
}
```

`(String) -> Unit` is a **function type** — "takes String, returns nothing".

---

# Lambdas — CalculatorView

In `CalculatorView`, behaviour is defined with **lambdas**:

```kotlin
val onDigitPressed: (String) -> Unit = { digit ->
    if (userIsTypingNumber) {
        displayText = if (displayText == "0") digit else displayText + digit
    } else {
        displayText = if (digit == ".") "0." else digit
    }
    userIsTypingNumber = true
}

val onOperationPressed: (String) -> Unit = { op ->
    calculatorBrain.unaryOperation(
        displayText.toDouble(),
        CalculatorBrain.Operation.parseOperation(op)
    )
    displayText = calculatorBrain.operand.toString()
    userIsTypingNumber = false
}
```

---

# Passing behaviour to the UI

Each button receives the appropriate lambda — **no** `if`/`when` in the component:

```kotlin
CalculatorButton(label = "7", onNumPressed = onDigitPressed)
CalculatorButton(label = "8", onNumPressed = onDigitPressed)
CalculatorButton(label = "+", onNumPressed = onOperationPressed, isOperation = true)
CalculatorButton(label = "=", onNumPressed = onOperationPressed, isOperation = true)
```

The same `CalculatorButton` works for digits and operations — only the passed function changes.

---

# Functional Programming — summary

| Conceito | No Calculator |
|----------|---------------|
| Function as value | `onDigitPressed: (String) -> Unit` |
| Pure function | `add(a, b) = a + b` |
| Higher-order | `CalculatorButton(..., onNumPressed = ...)` |
| Map of functions | `binaryOperations[op]?.invoke(a, b)` |
| Immutability | `val` for lambdas; state in `remember` |

Kotlin and Compose encourage this style — we will see more in **Jetpack Compose**.

---

# Jetpack Compose

- **Declarative** UI — we describe what we want to see, not how to draw pixel by pixel
- Substituto moderno das **Views XML** + `findViewById`
- Functions annotated with `@Composable` produce UI
- Automatic recomposition when **state** changes

```kotlin
// XML + View                    // Compose
TextView(this)                   Text("Hello")
LinearLayout                     Column { ... }
setContentView(layout)           setContent { MyScreen() }
```

---

# @Composable

A Composable function describes a piece of interface:

```kotlin
@Composable
fun Greeting(name: String) {
    Text(text = "Hello, $name!")
}
```

Basic rules:
- Can only be called from another `@Composable` function or from `setContent { }`
- Does not return a `View` — produces UI through the Compose compiler
- May be called multiple times (recomposition)

---

# MainActivity with Compose

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            CalculatorTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    CalculatorView(modifier = Modifier.padding(innerPadding))
                }
            }
        }
    }
}
```

`setContent { }` is the Compose UI entry point in the Activity.

---

# Text

Equivalent to `TextView` — shows text in the interface:

```kotlin
@Composable
fun MyText() {
    Text(
        text = "Hello, Compose!",
        style = MaterialTheme.typography.displayLarge,
        textAlign = TextAlign.End,
        modifier = Modifier
            .padding(16.dp)
            .fillMaxWidth()
    )
}
```

Common properties: `text`, `style`, `color`, `fontSize`, `textAlign`, `modifier`.

---

# Button

Equivalent to the Android `Button` — clickable area with text:

```kotlin
@Composable
fun MyButton() {
    Button(
        onClick = { println("Button clicked!") }
    ) {
        Text("Click me")
    }
}
```

The button content (label) is another Composable — usually a `Text`.

---

# Column

Stacks elements **vertically** (top to bottom):

```kotlin
Column(
    modifier = Modifier.fillMaxSize(),
    horizontalAlignment = Alignment.CenterHorizontally,
    verticalArrangement = Arrangement.Center
) {
    Text("First line")
    Text("Second line")
    Button(onClick = { }) { Text("OK") }
}
```

Equivalent to a `LinearLayout` with **vertical** orientation.

---

# Row

Stacks elements **horizontally** (left to right):

```kotlin
Row(
    modifier = Modifier.fillMaxWidth(),
    horizontalArrangement = Arrangement.SpaceEvenly,
    verticalAlignment = Alignment.CenterVertically
) {
    Button(onClick = { }) { Text("7") }
    Button(onClick = { }) { Text("8") }
    Button(onClick = { }) { Text("9") }
    Button(onClick = { }) { Text("+") }
}
```

Equivalent to a `LinearLayout` with **horizontal** orientation.

---

# Box

Stacks elements on top of each other — useful for aligning content:

```kotlin
Box(
    modifier = Modifier
        .size(120.dp)
        .background(Color.LightGray),
    contentAlignment = Alignment.Center
) {
    Text(
        text = "42",
        style = MaterialTheme.typography.displayLarge
    )
}
```

`contentAlignment` defines where content sits inside the box (centre, corner, etc.).

---

# Modifier

`Modifier` applies size, padding, alignment and other effects:

```kotlin
Text(
    text = displayText,
    modifier = Modifier
        .padding(16.dp)          // margem interior
        .fillMaxWidth()          // largura total
        .background(Color.Black) // background (optional)
)
```

We chain modifiers — **order matters**.

---

# Example — Text + Button + Column

```kotlin
@Composable
fun HelloScreen() {
    var count by remember { mutableStateOf(0) }

    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        Text(
            text = "Clicaste $count vezes",
            style = MaterialTheme.typography.headlineMedium
        )
        Button(onClick = { count++ }) {
            Text("Incrementar")
        }
    }
}
```

`remember` + `mutableStateOf` hold state — when it changes, the UI **recomposes**.

---

# Example — grid with Row and Column

A grid is a `Column` of `Row`s:

```kotlin
Column(
    modifier = Modifier.fillMaxSize(),
    horizontalAlignment = Alignment.CenterHorizontally
) {
    Text(
        text = displayText,
        modifier = Modifier.padding(16.dp).fillMaxWidth(),
        textAlign = TextAlign.End,
        style = MaterialTheme.typography.displayLarge
    )
    Row {
        CalculatorButton(label = "7", onNumPressed = onDigitPressed)
        CalculatorButton(label = "8", onNumPressed = onDigitPressed)
        CalculatorButton(label = "9", onNumPressed = onDigitPressed)
        CalculatorButton(label = "+", onNumPressed = onOperationPressed, isOperation = true)
    }
    Row {
        CalculatorButton(label = "4", onNumPressed = onDigitPressed)
        // ...
    }
}
```

---

# Layouts Compose — summary

| Layout | Orientation | XML equivalent | Typical use |
|--------|-----------|-----------------|------------|
| `Column` | vertical ↓ | `LinearLayout` vertical | forms, lists, screens |
| `Row` | horizontal → | `LinearLayout` horizontal | toolbars, grids, side-by-side buttons |
| `Box` | overlay | `FrameLayout` | badges, centred text over image |

Basic components: `Text` (text), `Button` (clickable action).

---

# Preview

Android Studio shows the UI **without running** the app on the emulator:

```kotlin
@Preview(showBackground = true)
@Composable
fun CalculatorViewPreview() {
    CalculatorTheme {
        CalculatorView()
    }
}
```

Useful for iterating quickly on Composable design.

---

# Side effects in Compose

So far, state changed with **clicks** (`onClick`). But often we need to:

- Load data from an **API** when opening the screen
- Start an **animation** or timer
- Navigate after a **delay**
- React when a **parameter** changes

These actions are **side effects** — they are not part of the visual UI description.

---

# LaunchedEffect

`LaunchedEffect` runs **suspend** code (coroutines) when the Composable enters composition:

```kotlin
@Composable
fun UserScreen(userId: String) {
    var userName by remember { mutableStateOf("Loading...") }

    LaunchedEffect(userId) {
        val user = api.fetchUser(userId)   // suspend function
        userName = user.name
    }

    Text(text = userName)
}
```

It is **automatically** cancelled when the Composable leaves the screen.

---

# LaunchedEffect — when to use

| Situation | Use |
|----------|------|
| Show UI based on state | `Text`, `Column`, etc. |
| Keep a value across recompositions | `remember` + `mutableStateOf` |
| Action when clicking a button | `onClick` |
| Code on entering the screen or when a key changes | `LaunchedEffect` |

`LaunchedEffect` **does not replace** `onClick` — it runs in the composition lifecycle, not on a user event.

---

# LaunchedEffect(Unit) — uma vez

`Unit` as key means: run **once** when entering the screen:

```kotlin
@Composable
fun NewsScreen() {
    var headlines by remember { mutableStateOf<List<String>>(emptyList()) }
    var isLoading by remember { mutableStateOf(true) }

    LaunchedEffect(Unit) {
        headlines = api.fetchHeadlines()
        isLoading = false
    }

    if (isLoading) {
        Text("Loading news...")
    } else {
        Column {
            headlines.forEach { Text(it) }
        }
    }
}
```

Equivalent to `onCreate` / `onResume` for loading data into the UI.

---

# LaunchedEffect(key) — react to changes

When the **key** changes, the previous effect is **cancelled** and a new one starts:

```kotlin
@Composable
fun ProductDetail(productId: Int) {
    var price by remember { mutableStateOf<Double?>(null) }

    LaunchedEffect(productId) {
        price = api.fetchPrice(productId)
    }

    Text(text = price?.let { "€$it" } ?: "—")
}
```

If `productId` goes from `1` to `2`, the request for product `1` is cancelled.

---

# Example — timer

`LaunchedEffect` with `delay` to update the UI periodically:

```kotlin
@Composable
fun TimerScreen() {
    var seconds by remember { mutableIntStateOf(0) }

    LaunchedEffect(Unit) {
        while (true) {
            delay(1_000)
            seconds++
        }
    }

    Text(
        text = "$seconds s",
        style = MaterialTheme.typography.displayLarge
    )
}
```

The `while (true)` is safe — when leaving the screen, the coroutine is **cancelled**.

---

# LaunchedEffect vs onClick

```kotlin
@Composable
fun SearchScreen() {
    var query by remember { mutableStateOf("") }
    var results by remember { mutableStateOf<List<String>>(emptyList()) }

    // Loads initial suggestions when opening the screen
    LaunchedEffect(Unit) {
        results = api.fetchSuggestions()
    }

  // Search when the user presses the button
    Column {
        TextField(value = query, onValueChange = { query = it })
        Button(onClick = {
            // onClick is NOT suspend — use a scope or ViewModel
        }) { Text("Pesquisar") }
    }
}
```

For user actions with suspend code, use `rememberCoroutineScope()`:

```kotlin
val scope = rememberCoroutineScope()
Button(onClick = {
    scope.launch { results = api.search(query) }
}) { Text("Pesquisar") }
```

---

# LaunchedEffect — summary

- Runs inside a `@Composable`, in a **coroutine** tied to the UI lifecycle
- **Cancels** automatically when the Composable is no longer visible
- `LaunchedEffect(Unit)` → runs once when entering the screen
- `LaunchedEffect(key)` → reruns when `key` changes
- Ideal for: REST API, animations, timers, navigation with delay
- For clicks: `rememberCoroutineScope()` + `scope.launch { }`

---

# DailyNews — fetching API data

The **DailyNews** app shows today's news obtained from a **REST API**:

```
HomeView  →  LaunchedEffect  →  HomeViewModel.fetchArticles()
                                        ↓
                                   OkHttp (HTTP GET)
                                        ↓
                              NewsAPI (JSON)
                                        ↓
                              List<Article>  →  LazyColumn
```

In this section: how to use **OkHttp** to make HTTP requests and parse the JSON response.

---

# OkHttp

**OkHttp** is a Square library for **HTTP/HTTPS** communication on Android:

- Cliente HTTP leve e eficiente
- Suporta GET, POST, PUT, DELETE, etc.
- **Asynchronous** requests (do not block the UI thread)
- Widely used with REST APIs

Alternativas: Retrofit (wrapper sobre OkHttp), Ktor, Volley.

---

# OkHttp dependency

Em `app/build.gradle.kts`:

```kotlin
dependencies {
    implementation(platform("com.squareup.okhttp3:okhttp-bom:4.11.0"))
    implementation("com.squareup.okhttp3:okhttp")
    implementation("com.squareup.okhttp3:logging-interceptor")
}
```

Internet permission in `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Without this permission, the HTTP request **fails** silently or with a network error.

---

# NewsAPI — endpoint REST

DailyNews consumes the [NewsAPI](https://newsapi.org/) — response in **JSON**:

```
GET https://newsapi.org/v2/top-headlines?country=us&apiKey=YOUR_API_KEY
```

Example response:

```json
{
  "status": "ok",
  "totalResults": 20,
  "articles": [
    {
      "title": "Breaking news headline",
      "description": "Short summary of the article...",
      "url": "https://example.com/article",
      "urlToImage": "https://example.com/image.jpg",
      "publishedAt": "2026-07-15T10:00:00Z"
    }
  ]
}
```

---

# OkHttp — basic GET request

Three steps: **client** → **request** → **execute**:

```kotlin
val client = OkHttpClient()

val request = Request.Builder()
    .url("https://newsapi.org/v2/top-headlines?country=us&apiKey=YOUR_API_KEY")
    .build()

client.newCall(request).enqueue(object : Callback {
    override fun onFailure(call: Call, e: IOException) {
        // network error (no internet, timeout, etc.)
        Log.e("DailyNews", "Erro: ${e.message}")
    }

    override fun onResponse(call: Call, response: Response) {
        // response received — process JSON
    }
})
```

`enqueue()` runs in the **background** — the UI does not block.

---

# OkHttp — processar a resposta

Inside `onResponse`, we read the body and check the HTTP status code:

```kotlin
override fun onResponse(call: Call, response: Response) {
    response.use {
        if (!response.isSuccessful) {
            throw IOException("Unexpected code: ${response.code}")
        }
        val jsonString = response.body!!.string()
        val jsonResult = JSONObject(jsonString)

        if (jsonResult.getString("status") == "ok") {
            val articlesJson = jsonResult.getJSONArray("articles")
            // parse each article...
        }
    }
}
```

`response.use { }` ensures the body is **closed** after reading.

---

# Modelo Article — parse JSON

Each JSON object becomes a Kotlin `Article`:

```kotlin
class Article(
    var title: String? = null,
    var description: String? = null,
    var urlToImage: String? = null,
    var url: String? = null,
    var publishedAt: Date? = null
) {
    companion object {
        fun fromJson(jsonObject: JSONObject): Article {
            return Article(
                title       = jsonObject.getString("title"),
                description = jsonObject.optString("description", null),
                url         = jsonObject.getString("url"),
                urlToImage  = jsonObject.optString("urlToImage", null),
                publishedAt = jsonObject.getString("publishedAt").toDate()
            )
        }
    }
}
```

---

# HomeViewModel — fetchArticles()

O ViewModel junta OkHttp + JSON parsing + **StateFlow**:

```kotlin
class HomeViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(ArticlesState())
    val uiState: StateFlow<ArticlesState> = _uiState.asStateFlow()

    fun fetchArticles(category: String) {
        _uiState.value = ArticlesState(isLoading = true)

        val client = OkHttpClient()
        val cat = if (category.isNotEmpty()) "&category=$category" else ""
        val request = Request.Builder()
            .url("https://newsapi.org/v2/top-headlines?country=us$cat&apiKey=YOUR_API_KEY")
            .build()

        client.newCall(request).enqueue(/* Callback — see previous slide */)
    }
}
```

---

# HomeViewModel — full Callback

```kotlin
client.newCall(request).enqueue(object : Callback {
    override fun onFailure(call: Call, e: IOException) {
        _uiState.value = ArticlesState(
            isLoading = false,
            error = e.message ?: "Erro de rede"
        )
    }

    override fun onResponse(call: Call, response: Response) {
        response.use {
            if (!response.isSuccessful) throw IOException("Code $response")
            val articlesResult = arrayListOf<Article>()
            val jsonResult = JSONObject(response.body!!.string())

            if (jsonResult.getString("status") == "ok") {
                val articlesJson = jsonResult.getJSONArray("articles")
                for (i in 0 until articlesJson.length()) {
                    articlesResult.add(
                        Article.fromJson(articlesJson.getJSONObject(i))
                    )
                }
            }
            _uiState.value = ArticlesState(
                isLoading = false,
                articles = articlesResult
            )
        }
    }
})
```

---

# ArticlesState — UI state

```kotlin
data class ArticlesState(
    val articles: ArrayList<Article> = arrayListOf(),
    val error: String = "",
    val isLoading: Boolean = false,
)
```

Possible states:

- `isLoading = true` → show "Loading articles..."
- non-empty `error` → show an error message
- filled `articles` → show a `LazyColumn` with news

---

# HomeView — connect API to UI

`LaunchedEffect` fires the request; `collectAsState` observes the result:

```kotlin
@Composable
fun HomeView(category: String) {
    val viewModel: HomeViewModel = viewModel()
    val state by viewModel.uiState.collectAsState()

    LaunchedEffect(Unit) {
        viewModel.fetchArticles(category)
    }

    when {
        state.isLoading -> Text("Loading articles...")
        state.error.isNotEmpty() -> Text("Erro: ${state.error}")
        state.articles.isEmpty() -> Text("No articles found!")
        else -> LazyColumn {
            items(state.articles) { article ->
                RowArticle(article = article)
            }
        }
    }
}
```

---

# Full DailyNews flow

```
1. HomeView enters composition
2. LaunchedEffect calls viewModel.fetchArticles()
3. OkHttpClient performs GET to NewsAPI (background thread)
4. onResponse parses JSON → List<Article>
5. _uiState.value updated
6. collectAsState() triggers recomposition
7. LazyColumn shows RowArticle for each news item
```

**Rule:** never do HTTP on the **Main Thread** — use `enqueue()` or coroutines.

---

# OkHttp — summary

| Component | Role |
|------------|--------|
| `OkHttpClient()` | reusable HTTP client |
| `Request.Builder().url(...).build()` | builds the GET/POST request |
| `client.newCall(request).enqueue(...)` | executes asynchronously |
| `Callback.onFailure` | handles network errors |
| `Callback.onResponse` | reads `response.body` and parses JSON |
| `StateFlow` + `collectAsState` | exposes data to the Compose UI |

Next step: **Retrofit** (OkHttp + annotations) or **Room** for local cache.

---

# DailyNews — navigation

The **DailyNews** app uses two navigation bars:

- **Top Bar** (`TopAppBar`) — screen title, back button, share, bookmark
- **Bottom Bar** (`BottomAppBar`) — alternar entre Home, Technology, Sports, Bookmarks

Both live inside a **`Scaffold`** — Material Design layout with slots for bars and content.

---

# Scaffold

`Scaffold` organises the screen into fixed zones:

```kotlin
Scaffold(
    modifier = Modifier.fillMaxSize(),
    topBar = {
        MyTopAppBar(navController, title, isBaseScreen, articleString)
    },
    bottomBar = {
        MyBottomAppBar(navController)
    }
) { innerPadding ->
    NavHost(
        navController = navController,
        startDestination = Screen.Home.route,
        modifier = Modifier.padding(innerPadding)
    ) {
        composable(Screen.Home.route) { HomeView(...) }
        composable(Screen.Technology.route) { HomeView(category = "technology") }
        composable(Screen.Sports.route) { HomeView(category = "sports") }
        composable(Screen.ReadLater.route) { ReadLaterView(...) }
        composable(Screen.Article.route) { ArticleDetail(...) }
    }
}
```

`innerPadding` prevents content from sitting **under** the bars.

---

# Rotas — sealed class Screen

Each navigation destination has a **route** (string):

```kotlin
sealed class Screen(val route: String) {
    object Home       : Screen("home")
    object Technology : Screen("technology")
    object Sports     : Screen("sports")
    object ReadLater  : Screen("read_later")
    object Article    : Screen("article/{articleJson}")
}
```

`NavController` uses these routes to navigate between screens:

```kotlin
navController.navigate(Screen.Technology.route)   // go to Technology
navController.popBackStack()                      // go back to the previous screen
```

---

# Bottom Bar — NavigationBar

The bottom bar uses `NavigationBar` + `NavigationBarItem` (Material 3):

```kotlin
data class BottomNavigationItem(
    val title: String,
    val selectedIcon: ImageVector,
    val unselectedIcon: ImageVector,
    val screen: Screen,
)
```

Each item has:
- **title** — visible label ("Home", "Sports", …)
- **icons** — filled when selected, outlined when not
- **screen** — destination route on click

---

# MyBottomAppBar

```kotlin
@Composable
fun MyBottomAppBar(navController: NavController) {
    var selectedItemIndex by rememberSaveable { mutableIntStateOf(0) }

    val items = listOf(
        BottomNavigationItem("Home", Icons.Filled.Home, Icons.Outlined.Home, Screen.Home),
        BottomNavigationItem("Technology", Icons.Filled.DateRange, Icons.Outlined.DateRange, Screen.Technology),
        BottomNavigationItem("Sports", Icons.Filled.Settings, Icons.Outlined.Settings, Screen.Sports),
        BottomNavigationItem("Bookmark", Icons.Filled.FavoriteBorder, Icons.Outlined.FavoriteBorder, Screen.ReadLater),
    )

    BottomAppBar {
        NavigationBar {
            items.forEachIndexed { index, item ->
                NavigationBarItem(
                    selected = selectedItemIndex == index,
                    onClick = {
                        selectedItemIndex = index
                        navController.navigate(item.screen.route)
                    },
                    label = { Text(item.title) },
                    icon = {
                        Icon(
                            imageVector = if (index == selectedItemIndex)
                                item.selectedIcon else item.unselectedIcon,
                            contentDescription = item.title
                        )
                    }
                )
            }
        }
    }
}
```

---

# Bottom Bar — detalhes

- `rememberSaveable` — keeps the selected item after screen rotation
- `selectedItemIndex == index` — destaca o item ativo
- `navController.navigate(route)` — changes screen on click
- **filled** vs **outlined** icon — visual feedback for selected state

```
┌─────────────────────────────────────┐
│  🏠 Home   📅 Tech   ⚙ Sports  ♡ BM │  ← Bottom Bar
└─────────────────────────────────────┘
```

---

# Top Bar — TopAppBar

The top bar shows the **title** and contextual **actions**:

```kotlin
@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun MyTopAppBar(
    navController: NavController,
    title: String = "Home",
    isBaseScreen: Boolean = true,
    articleString: String?
) {
    TopAppBar(
        title = {
            Text(
                text = title,
                maxLines = 1,
                overflow = TextOverflow.Ellipsis
            )
        },
        navigationIcon = { /* back button — see next slide */ },
        actions = { /* share and bookmark — see next slide */ }
    )
}
```

Three zones: `navigationIcon` (left), `title` (centre), `actions` (right).

---

# Top Bar — back button

On **detail** screens (`isBaseScreen = false`), the ← button appears:

```kotlin
navigationIcon = {
    if (!isBaseScreen) {
        IconButton(onClick = { navController.popBackStack() }) {
            Icon(
                imageVector = Icons.Filled.ArrowBack,
                contentDescription = "Back"
            )
        }
    }
}
```

- Base screens (Home, Sports, …) → `isBaseScreen = true` → **no** back button
- Article screen → `isBaseScreen = false` → back button visible

---

# Top Bar — actions (Share and Bookmark)

On the article detail screen, icons appear on the right:

```kotlin
actions = {
    if (!isBaseScreen) {
        IconButton(onClick = {
            val sendIntent = Intent().apply {
                action = Intent.ACTION_SEND
                putExtra(Intent.EXTRA_TEXT, article.title)
                putExtra(Intent.EXTRA_SUBJECT, article.description)
                type = "text/plain"
            }
            context.startActivity(Intent.createChooser(sendIntent, null))
        }) {
            Icon(Icons.Filled.Share, contentDescription = "Share")
        }

        IconButton(onClick = {
            // save article to the local database (Room)
        }) {
            Icon(Icons.Filled.FavoriteBorder, contentDescription = "Bookmark")
        }
    }
}
```

---

# MainActivity — wiring it all together

`MainActivity` manages bar state and passes it to `Scaffold`:

```kotlin
val navController = rememberNavController()
var title by remember { mutableStateOf("Home") }
var isBaseScreen by remember { mutableStateOf(true) }
var articleString by remember { mutableStateOf("") }

Scaffold(
    topBar = { MyTopAppBar(navController, title, isBaseScreen, articleString) },
    bottomBar = { MyBottomAppBar(navController) }
) { innerPadding ->
    NavHost(navController, startDestination = Screen.Home.route, ...) {
        composable(Screen.Home.route) {
            title = "Home"
            isBaseScreen = true
            HomeView(navController, category = "")
        }
        composable(Screen.Article.route) {
            isBaseScreen = false
            title = Article.fromJson(JSONObject(articleJson)).title ?: ""
            ArticleDetail(navController, articleJson)
        }
    }
}
```

Each route **updates** `title` and `isBaseScreen` → Top Bar recomposes.

---

# Top Bar vs Bottom Bar

| | Top Bar | Bottom Bar |
|--|---------|------------|
| Component | `TopAppBar` | `NavigationBar` + `BottomAppBar` |
| Position | top of screen | bottom of screen |
| Role | title, back, actions | navigation between main sections |
| Visible on | all screens | base screens (Home, Sports, …) |
| State | `title`, `isBaseScreen` | `selectedItemIndex` |
| Navigation | `popBackStack()` (back) | `navigate(route)` (sections) |

---

# Navigation bars — summary

- **`Scaffold`** — container with `topBar`, `bottomBar` and content slots
- **`NavHost` + `NavController`** — navigation between screens by routes
- **`NavigationBarItem`** — bottom bar item with icon + label
- **`TopAppBar`** — title + `navigationIcon` + `actions`
- **`isBaseScreen`** — controls whether to show back button and detail actions
- **`rememberSaveable`** — preserves bottom bar selection across rotations

Next step: **Navigation Compose** — arguments, transition animations.

---

# MVVM — Model-View-ViewModel

Architecture pattern that **separates** app responsibilities:

- **Model** — data and business logic (API, database, domain classes)
- **View** — visual interface (Compose, XML) — only **shows** and **reacts** to events
- **ViewModel** — intermediary — prepares data for the View and manages **state**

Goal: simple UI, testable logic, organised code.

---

# MVVM — overview

```
┌────────────────────── View (UI) ──────────────────────┐
│   HomeView                    ReadLaterView           │
└──────────┬──────────────────────────┬─────────────────┘
           │ observe uiState          │ getArticles()
           │ fetchArticles()          │
           ▼                          ▼
┌──────────────────── ViewModel ────────────────────────┐
│   HomeViewModel  ──────►  ArticlesState / StateFlow   │
└──────────┬────────────────────────────────────────────┘
           │
           ▼
┌────────────────────── Model ──────────────────────────┐
│   Article          OkHttp / NewsAPI       Room DB     │
└───────────────────────────────────────────────────────┘
```

The **View** never accesses the API or database directly.

---

# Model

Represents the **data** and the **source of truth**:

```kotlin
// Domain class
class Article(
    var title: String?,
    var description: String?,
    var urlToImage: String?,
    var url: String?,
    var publishedAt: Date?
)

// Data sources
OkHttp  →  NewsAPI (JSON remoto)
Room    →  ArticleCache (JSON local)
```

The Model **does not know** a screen exists — it only exposes data and operations.

---

# View

The **View** is the UI — in Compose, `@Composable` functions:

```kotlin
@Composable
fun HomeView(category: String) {
    val viewModel: HomeViewModel = viewModel()
    val state by viewModel.uiState.collectAsState()

    LaunchedEffect(Unit) {
        viewModel.fetchArticles(category)
    }

    if (state.isLoading) Text("Loading...")
    else LazyColumn {
        items(state.articles) { article ->
            RowArticle(article = article)
        }
    }
}
```

The View **does not** make HTTP requests — it only observes state and calls the ViewModel.

---

# ViewModel

The **ViewModel** manages UI state and coordinates the Model:

```kotlin
class HomeViewModel : ViewModel() {

    private val _uiState = MutableStateFlow(ArticlesState())
    val uiState: StateFlow<ArticlesState> = _uiState.asStateFlow()

    fun fetchArticles(category: String) {
        _uiState.value = ArticlesState(isLoading = true)
        // OkHttp → parse JSON → Article
        _uiState.value = ArticlesState(
            isLoading = false,
            articles = articlesResult
        )
    }
}
```

Exposes `uiState` (read-only) — the View **observes**, never mutates `_uiState` directly.

---

# MVVM data flow

```
  View (HomeView)
       │
       │  fetchArticles("technology")
       ▼
  ViewModel (HomeViewModel)
       │
       │  uiState = isLoading = true
       ▼
  Model (API / Room)
       │
       │  OkHttp GET NewsAPI → JSON response
       ▼
  ViewModel (HomeViewModel)
       │
       │  Article.fromJson() × N
       │  uiState = articles + isLoading = false
       ▼
  View (HomeView)
       │
       │  StateFlow emits → collectAsState → recomposition
       ▼
  LazyColumn shows articles
```

**Unidirecional:** View → ViewModel → Model → ViewModel → View

---

# ArticlesState — UI state

The ViewModel exposes **all state** in a single object:

```kotlin
data class ArticlesState(
    val articles: ArrayList<Article> = arrayListOf(),
    val error: String = "",
    val isLoading: Boolean = false,
)
```

```
                    fetchArticles()
                         │
                         ▼
                   ┌──────────┐
                   │ Loading  │
                   └────┬─────┘
          ┌──────────────┼──────────────┐
          │              │              │
    JSON ok         onFailure     lista vazia
          │              │              │
          ▼              ▼              ▼
    ┌──────────┐   ┌──────────┐   ┌──────────┐
    │ Success  │   │  Error   │   │  Empty   │
    └────┬─────┘   └────┬─────┘   └────┬─────┘
         │              │              │
         └──────── refresh / retry ────┘
                         │
                         ▼
                   ┌──────────┐
                   │ Loading  │
                   └──────────┘
```

The View decides **what to show** based on state — with no business logic.

---

# DailyNews — MVVM mapping

| Layer | DailyNews files | Responsibility |
|--------|---------------------|------------------|
| **Model** | `Article.kt`, `ArticleCache.kt`, `AppDatabase.kt` | data, JSON, Room |
| **View** | `HomeView.kt`, `ReadLaterView.kt`, `RowArticle.kt` | UI Compose |
| **ViewModel** | `HomeViewModel.kt`, `ReadLaterViewModel.kt` | state, OkHttp, cache |

```
  HomeView ──────────► HomeViewModel ──────────► Article + NewsAPI
                              │
  ReadLaterView ───► ReadLaterViewModel ──────► Article + Room
```

One ViewModel per **screen** or **feature**.

---

# ViewModel and lifecycle

The ViewModel **survives** screen rotations — the View is recreated, the ViewModel is **not**:

```
┌────────────────────── Activity ───────────────────────┐
│                                                       │
│   View (before) ──destroyed──►  View (after)          │
│        │                            │                 │
│        │      viewModel()           │ viewModel()     │
│        └────────────┬───────────────┘                 │
│                     ▼                                 │
│         ┌─────────────────────────┐                   │
│         │ ViewModel (keeps uiState) │                 │
│         └─────────────────────────┘                   │
│                                                       │
└───────────────────────────────────────────────────────┘
```

```kotlin
val viewModel: HomeViewModel = viewModel()  // same instance after rotation
```

Loaded data is **not lost** when rotating the phone.

---

# MVVM vs logic in the View

**Without MVVM** — everything in the Activity/Composable:

```
  ┌──────────┐
  │ HomeView │
  └────┬─────┘
       ├──────────────► OkHttp
       ├──────────────► Room
       └──────────────► JSON parse
```

**With MVVM** — separated responsibilities:

```
  ┌──────────┐      ┌────────────┐
  │ HomeView │ ───► │ ViewModel  │
  └──────────┘      └─────┬──────┘
                          ├──────────────► OkHttp
                          ├──────────────► Room
                          └──────────────► JSON parse
```

Benefits: simpler UI, ViewModel **testable** without an emulator, logic reuse.

---

# StateFlow + collectAsState

Reactive link between ViewModel and View:

```kotlin
// ViewModel — source of truth
private val _uiState = MutableStateFlow(ArticlesState())
val uiState: StateFlow<ArticlesState> = _uiState.asStateFlow()

// View — observes changes
val state by viewModel.uiState.collectAsState()
```

```
  ┌─────────────────┐
  │ _uiState        │  (privado)
  │ (MutableStateFlow)
  └────────┬────────┘
           │ asStateFlow()
           ▼
  ┌─────────────────┐
  │ uiState         │  (public)
  │ (StateFlow)     │
  └────────┬────────┘
           │ collectAsState()
           ▼
  ┌─────────────────┐
  │ View recomposes │
  └────────┬────────┘
           │ fetchArticles()
           ▼
  ┌─────────────────┐
  │ ViewModel       │ ──updates──► _uiState
  └─────────────────┘
```

When `_uiState` changes → View **recomposes** automatically.

---

# MVVM — summary

| Layer | Does | Does not |
|--------|-----|---------|
| **Model** | data, API, DB, business rules | know about the UI |
| **View** | show UI, user events | HTTP requests, SQL |
| **ViewModel** | UI state, call Model | references to Views/Context* |

\* Avoid storing `Context` in the ViewModel — use `viewModelScope` + callbacks.

Next step: **Clean Architecture** — Repository, UseCase, DI layers.

---

# DailyNews — Room

The **DailyNews** app stores favourite articles **locally** with **Room**:

- User taps ♡ on the Top Bar → article saved to the DB
- **Bookmarks** screen (`ReadLaterView`) → reads articles from the DB
- Works **offline** — no internet required

```
  NewsAPI (OkHttp)              Room (SQLite)
       │                              │
       ▼                              ▼
  HomeView — news              ReadLaterView — favourites
  (remote data)                (local data)
```

---

# What is Room?

**Room** is the Android library for **SQLite** databases with:

- **Compile-time verification** — erros SQL detetados ao compilar
- **Coroutines** — queries com `suspend`
- **Kotlin integration** — less boilerplate than raw SQLite

Three main components:

```
  @Entity  ──►  SQLite table
  @Dao      ──►  queries (SELECT, INSERT, DELETE)
  @Database ──►  wires Entity + Dao
```

---

# Room dependency

Em `app/build.gradle.kts`:

```kotlin
val roomVersion = "2.6.1"
implementation("androidx.room:room-runtime:$roomVersion")
ksp("androidx.room:room-compiler:$roomVersion")
implementation("androidx.room:room-ktx:$roomVersion")
```

- `room-runtime` — biblioteca Room
- `room-compiler` (KSP) — generates SQL code at **compile time**
- `room-ktx` — suporte a coroutines (`suspend`)

---

# Entity — ArticleCache

An **Entity** represents a **table** in the database:

```kotlin
@Entity
class ArticleCache(
    @field:PrimaryKey
    var url: String,
    var jsonContent: String? = null
)
```

| Field | Type | Description |
|-------|------|-----------|
| `url` | `String` | primary key — identifies the article |
| `jsonContent` | `String?` | artigo serializado em JSON |

We store the full article as **JSON** — easy to rebuild with `Article.fromJson()`.

---

# DAO — ArticleCacheDao

The **DAO** (Data Access Object) defines the SQL **operations**:

```kotlin
@Dao
interface ArticleCacheDao {

    @Query("SELECT * FROM ArticleCache")
    suspend fun getAll(): List<ArticleCache>

    @Query("SELECT * FROM ArticleCache WHERE url = :url")
    suspend fun getByUrl(url: String): ArticleCache

    @Query("DELETE FROM ArticleCache WHERE url = :url")
    suspend fun delete(url: String)

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insert(articleCache: ArticleCache)
}
```

Room **generates** the implementation — we do not write SQL manually in Kotlin code.

---

# Database — AppDatabase

The `@Database` class wires Entity and DAO:

```kotlin
@Database(entities = [ArticleCache::class], version = 1)
abstract class AppDatabase : RoomDatabase() {

    abstract fun articleCacheDao(): ArticleCacheDao

    companion object {
        @Volatile
        private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase? {
            if (INSTANCE == null) {
                synchronized(AppDatabase::class.java) {
                    if (INSTANCE == null) {
                        INSTANCE = Room.databaseBuilder(
                            context.applicationContext,
                            AppDatabase::class.java,
                            "db_news"
                        ).fallbackToDestructiveMigration().build()
                    }
                }
            }
            return INSTANCE
        }
    }
}
```

**Singleton** — a single DB instance for the whole app.

---

# Saving a bookmark — Top Bar

When tapping ♡ on the detail screen, the article is **inserted** into the DB:

```kotlin
IconButton(onClick = {
    GlobalScope.launch(Dispatchers.IO) {
        AppDatabase.getDatabase(context)
            ?.articleCacheDao()
            ?.insert(
                ArticleCache(
                    url = article.url ?: "",
                    jsonContent = articleString
                )
            )
    }
}) {
    Icon(Icons.Filled.FavoriteBorder, contentDescription = "Bookmark")
}
```

```
  User taps ♡
         │
         ▼
  ArticleCache(url, jsonContent)
         │
         ▼
  articleCacheDao.insert()  ──►  ArticleCache table
```

---

# Reading bookmarks — ReadLaterView

The **Bookmarks** screen reads saved articles via ViewModel:

```kotlin
@Composable
fun ReadLaterView() {
    val viewModel: HomeViewModel = viewModel()
    val state by viewModel.uiState.collectAsState()
    val context = LocalContext.current

    LaunchedEffect(Unit) {
        viewModel.getArticles(context)
    }

    // LazyColumn with state.articles...
}
```

```kotlin
fun getArticles(context: Context) {
    _uiState.value = ArticlesState(isLoading = true)
    viewModelScope.launch(Dispatchers.IO) {
        val cached = AppDatabase.getDatabase(context)
            ?.articleCacheDao()?.getAll()

        val articles = arrayListOf<Article>()
        for (a in cached ?: emptyList()) {
            a.jsonContent?.let {
                articles.add(Article.fromJson(JSONObject(it)))
            }
        }
        _uiState.value = ArticlesState(
            isLoading = false,
            articles = articles
        )
    }
}
```

---

# Room flow in DailyNews

```
  ┌─────────────┐     insert      ┌──────────────────┐
  │  Top Bar ♡  │ ──────────────► │  ArticleCache    │
  └─────────────┘                 │  (Room / SQLite) │
                                  └────────┬─────────┘
                                           │ getAll()
                                           ▼
  ┌─────────────┐     observe     ┌──────────────────┐
  │ ReadLater   │ ◄────────────── │  ViewModel       │
  │ View        │                 │  getArticles()   │
  └─────────────┘                 └──────────────────┘
         │
         ▼
  LazyColumn → RowArticle (offline)
```

---

# OkHttp vs Room

| | OkHttp (NewsAPI) | Room (SQLite) |
|--|------------------|---------------|
| Data | remote (internet) | local (device) |
| Screen | Home, Technology, Sports | Bookmarks |
| Format | API JSON | JSON stored in `ArticleCache` |
| Offline | ❌ needs internet | ✅ works offline |
| Operation | HTTP GET | SELECT / INSERT |

In DailyNews: **OkHttp** for today's news, **Room** for user favourites.

---

# Room — summary

| Component | Annotation | Role |
|------------|----------|--------|
| Entity | `@Entity` | defines table (`ArticleCache`) |
| DAO | `@Dao` | queries SQL (`getAll`, `insert`, `delete`) |
| Database | `@Database` | wires everything + `Room.databaseBuilder` |

Rules:
- Heavy queries on **`Dispatchers.IO`** — never on the Main Thread
- Use **`suspend`** on DAO functions (room-ktx)
- One DB instance (**Singleton**) via `getDatabase(context)`

Next step: **Repository** — unify OkHttp + Room into a single data source.

---

# Firebase

**Firebase** is a Google platform (**BaaS** — Backend as a Service) for mobile and web apps:

- **Authentication** — email/password login, Google, etc.
- **Firestore** — NoSQL cloud database, real-time
- **Cloud Messaging (FCM)** — push notifications
- **Analytics** — usage statistics
- **Storage** — files (images, videos)

No own server — Google manages the infrastructure.

---

# ShoppingList — Firebase example

The **ShoppingList** app uses Firebase for:

```
  Login (Firebase Auth)
         │
         ▼
  Home — list the user's carts (Firestore)
         │
         ▼
  Products — cart products (Firestore subcollection)
         │
         ▼
  Real-time synchronisation across devices
```

Each authenticated user sees **only their carts**.

---

# Firebase services in ShoppingList

| Service | Use in the app |
|---------|------------|
| **Firebase Auth** | login email + password |
| **Cloud Firestore** | carts and products in the cloud |
| **Firebase Analytics** | usage events (automatic) |
| **FCM** | push notifications (see BroadcastReceiver slides) |

```
  ┌─────────────┐     ┌─────────────────────────────┐
  │ Android App │ ◄──►│  Firebase (Google Cloud)    │
  └─────────────┘     │  Auth │ Firestore │ FCM     │
                      └─────────────────────────────┘
```

---

# Configuration — build.gradle

**Project** `build.gradle.kts`:

```kotlin
plugins {
    id("com.google.gms.google-services") version "4.4.2" apply false
}
```

**App** `build.gradle.kts`:

```kotlin
plugins {
    id("com.google.gms.google-services")
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:34.4.0"))
    implementation("com.google.firebase:firebase-analytics")
    implementation("com.google.firebase:firebase-auth")
    implementation("com.google.firebase:firebase-firestore")
}
```

File **`google-services.json`** (from the Firebase console) in the `app/` folder.

---

# Firebase Auth — login

Authentication with email and password:

```kotlin
class LoginViewModel : ViewModel() {

    fun login(onLoginSuccess: () -> Unit) {
        uiState.value = uiState.value.copy(isLoading = true)

        Firebase.auth.signInWithEmailAndPassword(
            uiState.value.email!!,
            uiState.value.password!!
        ).addOnCompleteListener { task ->
            if (task.isSuccessful) {
                uiState.value = uiState.value.copy(isLoading = false, error = null)
                onLoginSuccess()
            } else {
                uiState.value = uiState.value.copy(
                    isLoading = false,
                    error = "Wrong password or no internet connection"
                )
            }
        }
    }
}
```

```
  email + password  ──►  Firebase Auth  ──►  uid (unique user ID)
```

---

# Authenticated user

After login, we access the current user:

```kotlin
// MainActivity — skip login if already authenticated
LaunchedEffect(Unit) {
    val userID = Firebase.auth.currentUser?.uid
    if (userID != null) {
        navController.navigate("home")
    }
}

// HomeViewModel — create a cart associated with the user
val userID = Firebase.auth.currentUser?.uid
val cart = Cart(
    name = "New cart ${uiState.value.carts.size + 1}",
    owners = listOf(userID!!)
)
```

`currentUser?.uid` identifies the user in **all** Firestore operations.

---

# Cloud Firestore — structure

Firestore is **NoSQL** — data organised in **collections** and **documents**:

```
Firestore
└── carts/                          ← collection
    ├── abc123/                     ← document (Cart)
    │   ├── name: "Weekly shopping"
    │   ├── owners: ["uid_user_1"]
    │   └── products/               ← subcollection
    │       ├── prod1/              ← document (Product)
    │       │   ├── name: "Milk"
    │       │   └── checked: false
    │       └── prod2/
    │           ├── name: "Bread"
    │           └── checked: true
    └── def456/
        └── ...
```

Equivalent to JSON in the cloud — **no SQL**, **no fixed schemas**.

---

# Cart model

```kotlin
data class Cart(
    var docId: String? = null,
    var name: String? = null,
    var owners: List<String>? = null,
)
```

Firestore converts automatically between Kotlin `Cart` and JSON documents:

```kotlin
// Kotlin → Firestore
db.collection("carts").add(cart)

// Firestore → Kotlin
val cart = doc.toObject(Cart::class.java)
cart?.docId = doc.id
```

---

# Firestore — reading data

Get the current user's carts:

```kotlin
class CartRepository(private val db: FirebaseFirestore) {

    fun fetchCarts(): Flow<ResultWrapper<List<Cart>>> = flow {
        emit(ResultWrapper.Loading())

        val query = db.collection("carts")
            .whereArrayContains("owners", Firebase.auth.currentUser?.uid!!)

        query.snapshotFlow().collect { snapshot ->
            val carts = mutableListOf<Cart>()
            for (doc in snapshot.documents) {
                val cart = doc.toObject(Cart::class.java)
                cart?.docId = doc.id
                cart?.let { carts.add(it) }
            }
            emit(ResultWrapper.Success(carts.toList()))
        }
    }.flowOn(Dispatchers.IO)
}
```

`whereArrayContains("owners", uid)` — only carts where the user is in `owners`.

---

# Firestore — writing data

Create a new cart:

```kotlin
fun createCart(cart: Cart): Flow<ResultWrapper<Unit>> = flow {
    emit(ResultWrapper.Loading())

    db.collection("carts")
        .add(cart)          // generates document ID automatically
        .await()

    emit(ResultWrapper.Success(Unit))
}.flowOn(Dispatchers.IO)
```

```
  Cart(name, owners)  ──►  db.collection("carts").add(cart)  ──►  Firestore
```

Common operations:

| Operation | Code |
|----------|--------|
| Create | `.add(obj)` or `.document(id).set(obj)` |
| Read | `.get()` or `.addSnapshotListener { }` |
| Update | `.document(id).update("field", value)` |
| Delete | `.document(id).delete()` |

---

# Firestore — tempo real

`addSnapshotListener` notifies the app when data **changes**:

```kotlin
fun fetchProducts(cartId: String) {
    db.collection("carts")
        .document(cartId)
        .collection("products")
        .addSnapshotListener { snapshot, error ->
            if (error != null) return@addSnapshotListener

            val products = mutableListOf<Product>()
            for (doc in snapshot?.documents ?: emptyList()) {
                val product = doc.toObject(Product::class.java)
                product?.docId = doc.id
                product?.let { products.add(it) }
            }
            uiState.value = uiState.value.copy(products = products)
        }
}
```

User A marks an item ✓ → User B sees the change **instantly**.

---

# Firestore — updating a field

Mark a product as purchased:

```kotlin
fun checkItem(product: Product, checked: Boolean) {
    db.collection("carts")
        .document(cartId!!)
        .collection("products")
        .document(product.docId!!)
        .update("checked", checked)
        .addOnSuccessListener {
            Log.d(TAG, "DocumentSnapshot successfully updated!")
        }
}
```

```
  checkItem(prod, true)  ──►  update("checked", true)  ──►  listener fires  ──►  UI updates
```

---

# ShoppingList + Firebase flow

```
  ┌──────────┐   signIn    ┌──────────────┐
  │ LoginView│ ──────────► │ Firebase Auth │
  └──────────┘             └──────┬───────┘
                                  │ uid
  ┌──────────┐   fetchCarts       ▼
  │ HomeView │ ◄──────────  ┌──────────────┐
  └──────────┘              │  Firestore   │
       │                    │  collection  │
       │ createCart          │  "carts"     │
       └──────────────────► └──────┬───────┘
                                  │
  ┌────────────┐  snapshotListener ▼
  │ ProductsView│ ◄──────── subcollection "products"
  └────────────┘
```

---

# Firebase vs OkHttp vs Room

| | Firebase Firestore | OkHttp (REST) | Room (SQLite) |
|--|-------------------|---------------|---------------|
| Location | cloud (Google) | external server | device |
| Synchronisation | real-time | manual (pull) | local only |
| Authentication | built-in (Auth) | manual (tokens) | N/A |
| Offline | automatic cache | ❌ | ✅ |
| Example | ShoppingList | DailyNews | DailyNews bookmarks |

Choose by case: **Firebase** for shared cloud data with sync; **Room** for offline cache; **OkHttp** for public REST APIs.

---

# Firebase — summary

| Service | Kotlin API | Role |
|---------|-----------|--------|
| Auth | `Firebase.auth` | login, `currentUser?.uid` |
| Firestore | `Firebase.firestore` | CRUD in the cloud |
| Analytics | automatic | usage statistics |
| FCM | `FirebaseMessaging` | push notifications |

Rules:
- Configure **`google-services.json`** and the Gradle plugin
- Define **Security Rules** in the Firebase console (who can read/write)
- Firestore listeners on the **background** — update UI via ViewModel
- Never expose secret keys in code — Auth manages tokens

Next step: **Clean Architecture** + **Repository** with Firebase and Room.

---

# Clean Architecture

Pattern that organises code into **layers** with clear responsibilities:

- Each layer only knows the layer **immediately below**
- Business logic **independent** of UI and database
- Easy to **test**, **maintain** and **replace** implementations

In **ShoppingList**, the simplified structure:

```
  Presentation  →  ViewModel  →  Repository  →  Firebase
  (Compose UI)     (state)       (data)          (source)
```

---

# Clean Architecture — layers

```
┌─────────────────────────────────────────────────────┐
│              Presentation (UI)                       │
│   HomeView · LoginView · KartView · AddKartView     │
└────────────────────────┬────────────────────────────┘
                         │ observes state / calls methods
                         ▼
┌─────────────────────────────────────────────────────┐
│              ViewModel                               │
│   HomeViewModel · LoginViewModel · KartViewModel    │
└────────────────────────┬────────────────────────────┘
                         │ uses Repository
                         ▼
┌─────────────────────────────────────────────────────┐
│              Repository (Data)                       │
│   KartRepository · ProductRepository · LoginRepository │
└────────────────────────┬────────────────────────────┘
                         │ accesses Firebase
                         ▼
┌─────────────────────────────────────────────────────┐
│              Data Source                             │
│   Firestore · Firebase Auth                         │
└─────────────────────────────────────────────────────┘
```

The UI **never** calls Firestore directly.

---

# ShoppingList — folder structure

```
upca.example.shoppinglist/
├── ShoppingListApp.kt          @HiltAndroidApp
├── AppModule.kt                Hilt module (@Provides)
├── MainActivity.kt             @AndroidEntryPoint + Screen
├── models/
│   ├── Kart.kt
│   ├── Product.kt
│   └── User.kt
├── repositories/
│   ├── KartRepository.kt
│   ├── ProductRepository.kt
│   ├── LoginRepository.kt
│   ├── ResultWrapper.kt
│   └── RepositoryHelpers.kt
└── ui/
    ├── home/         HomeView + HomeViewModel
    │   └── kart/     KartView · AddKartView · AddProductView
    ├── login/        LoginView + LoginViewModel
    └── components/   MyTopBar
```

Clear separation: **UI**, **logic**, **data**.

---

# Without vs With Clean Architecture

**Without** — ViewModel accesses Firebase directly:

```
  HomeViewModel  ──►  Firebase.firestore  (tight coupling)
```

**With** — ViewModel uses Repository:

```
  HomeViewModel  ──►  KartRepository  ──►  FirebaseFirestore
```

Benefits:
- Swap Firestore for Room **without changing** the ViewModel
- Test ViewModel with a **fake Repository**
- Reusable and readable code

---

# Model — Kart

```kotlin
data class Kart(
    var id: String? = null,
    var name: String? = null,
    var userIds: List<String>? = null,
)
```

Firestore:

```
karts/{kartId}
  ├── name
  ├── userIds: [uid1, uid2]
  └── products/          ← subcollection
        └── {productId}
```

---

# Repository — KartRepository

Encapsulates **how** to fetch and store data:

```kotlin
class KartRepository @Inject constructor(
    private val db: FirebaseFirestore
) {
    fun fetch(): Flow<ResultWrapper<List<Kart>>> = flow {
        emit(ResultWrapper.Loading())
        val result = db.collection("karts")
            .whereArrayContains("userIds", Firebase.auth.currentUser?.uid!!)
            .get()
            .await()

        val karts = result.documents.mapNotNull { doc ->
            doc.toObject(Kart::class.java)?.also { it.id = doc.id }
        }
        emit(ResultWrapper.Success(karts))
    }.flowOn(Dispatchers.IO)

    fun add(kart: Kart): Flow<ResultWrapper<Unit>> = flow { /* ... */ }
}
```

The ViewModel **does not know** that data comes from Firestore.

---

# ResultWrapper — uniform states

```kotlin
sealed class ResultWrapper<T>(
    val data: T? = null,
    val message: String? = null
) {
    class Success<T>(data: T) : ResultWrapper<T>(data)
    class Error<T>(message: String, data: T? = null) : ResultWrapper<T>(data, message)
    class Loading<T>(data: T? = null) : ResultWrapper<T>(data)
}
```

The ViewModel handles **all** repositories the same way — Loading / Success / Error.

---

# HomeViewModel — presentation layer

```kotlin
@HiltViewModel
class HomeViewModel @Inject constructor(
    val kartRepository: KartRepository   // injected by Hilt
) : ViewModel() {

    private val _uiState = MutableStateFlow(HomeViewState())
    val uiState: StateFlow<HomeViewState> = _uiState.asStateFlow()

    fun fetchKarts() {
        kartRepository.fetch().onEach { result ->
            when (result) {
                is ResultWrapper.Loading ->
                    _uiState.value = _uiState.value.copy(isLoading = true)
                is ResultWrapper.Success ->
                    _uiState.value = _uiState.value.copy(
                        karts = result.data ?: emptyList(),
                        isLoading = false
                    )
                is ResultWrapper.Error ->
                    _uiState.value = _uiState.value.copy(
                        isLoading = false,
                        error = result.message
                    )
            }
        }.launchIn(viewModelScope)
    }
}
```

`_uiState` private · `uiState` public (read-only).

---

# HomeView — observing state

```kotlin
@Composable
fun HomeView(navController: NavController) {
    val viewModel: HomeViewModel = hiltViewModel()
    val uiState by viewModel.uiState.collectAsState()

    LaunchedEffect(Unit) {
        viewModel.fetchKarts()
    }

    when {
        uiState.isLoading -> Text("Loading karts...")
        uiState.karts.isEmpty() -> Text("No karts found!")
        else -> LazyColumn {
            items(uiState.karts) { kart ->
                Text(kart.name ?: "")
            }
        }
    }
}
```

The View **only observes** and **fires events** — it does not know about Firestore.

---

# LoginRepository — Auth + Firestore

```kotlin
class LoginRepository @Inject constructor(
    private val auth: FirebaseAuth,
    private val db: FirebaseFirestore
) {
    fun login(email: String, password: String): Flow<ResultWrapper<Unit>> = flow {
        emit(ResultWrapper.Loading())
        auth.signInWithEmailAndPassword(email, password).await()

        val user = auth.currentUser
        db.collection("users")
            .document(user?.uid!!)
            .set(User(name = user.displayName, email = user.email, id = user.uid))
            .await()

        emit(ResultWrapper.Success(Unit))
    }.flowOn(Dispatchers.IO)
}
```

Auth **and** profile persistence live in the Repository — `LoginViewModel` only handles `ResultWrapper`.

---

# Typed routes — sealed class Screen

```kotlin
sealed class Screen(val route: String) {
    object Home : Screen("home")
    object Login : Screen("login")
    object AddKart : Screen("add_kart")
    object Kart : Screen("kart/{kartId}")
    object AddProduct : Screen("add_product/{kartId}")
}
```

```kotlin
navController.navigate(Screen.Kart.route.replace("{kartId}", kart.id!!))
```

Avoids typos and makes refactoring easier — better than loose strings.

---

# Dagger Hilt — what is it?

**Dependency Injection (DI)** — the framework **creates and wires** objects for us:

```
  Without DI:  ViewModel creates KartRepository creates FirebaseFirestore
  With DI:     Hilt injects KartRepository into the ViewModel
               Hilt injects FirebaseFirestore into KartRepository
```

**Dagger Hilt** — official DI for Android, integrated with:
- `ViewModel` (`@HiltViewModel`)
- `Activity` (`@AndroidEntryPoint`)
- Compose (`hiltViewModel()`)

---

# Hilt — Gradle configuration

```kotlin
// build.gradle.kts (app)
plugins {
    id("com.google.dagger.hilt.android")
    id("com.google.devtools.ksp")
}

dependencies {
    implementation("com.google.dagger:hilt-android:2.60.1")
    ksp("com.google.dagger:hilt-android-compiler:2.60.1")
    implementation("androidx.hilt:hilt-navigation-compose:1.3.0")
}
```

KSP generates injection code at **compile time** — errors detected early.

---

# @HiltAndroidApp

Annotated `Application` class — Hilt entry point:

```kotlin
@HiltAndroidApp
class ShoppingListApp : Application()
```

`AndroidManifest.xml`:

```xml
<application android:name=".ShoppingListApp" ... >
```

Hilt initialises the **dependency graph** when the app starts.

---

# AppModule — providing dependencies

When Hilt does not know how to create an object, we use `@Module` + `@Provides`:

```kotlin
@Module
@InstallIn(SingletonComponent::class)
object AppModule {

    @Provides
    @Singleton
    fun firestore(): FirebaseFirestore =
        FirebaseFirestore.getInstance()

    @Provides
    @Singleton
    fun auth(): FirebaseAuth = Firebase.auth
}
```

```
  AppModule
     │
     ├── @Provides firestore()  ──►  FirebaseFirestore
     └── @Provides auth()       ──►  FirebaseAuth
              │
              ├── KartRepository(db)
              ├── ProductRepository(db)
              └── LoginRepository(auth, db)
```

---

# @Inject — automatic injection

Classes with `@Inject constructor` are created by Hilt:

```kotlin
class KartRepository @Inject constructor(
    private val db: FirebaseFirestore   // comes from AppModule
)
```

Hilt resolves the chain:

```
  HomeViewModel needs KartRepository
       └── KartRepository needs FirebaseFirestore
              └── AppModule.firestore() provides FirebaseFirestore
```

We do not write `KartRepository(FirebaseFirestore.getInstance())` manually.

---

# @HiltViewModel + hiltViewModel()

**Annotated ViewModel:**

```kotlin
@HiltViewModel
class HomeViewModel @Inject constructor(
    val kartRepository: KartRepository
) : ViewModel()
```

**Compose** gets an injected instance:

```kotlin
@Composable
fun HomeView(navController: NavController) {
    val viewModel: HomeViewModel = hiltViewModel()
    val uiState by viewModel.uiState.collectAsState()

    LaunchedEffect(Unit) { viewModel.fetchKarts() }
}
```

`hiltViewModel()` vs `viewModel()` — only the first injects Hilt dependencies.

---

# @AndroidEntryPoint

Activities and Fragments that use injection need the annotation:

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            // Scaffold + MyTopBar + NavHost(Screen.Home, Screen.Login, ...)
        }
    }
}
```

| Annotation | Where | Role |
|----------|------|--------|
| `@HiltAndroidApp` | Application | starts Hilt |
| `@AndroidEntryPoint` | Activity / Fragment | enables injection |
| `@HiltViewModel` | ViewModel | injects into the ViewModel |
| `@Inject constructor` | Repository, etc. | requests dependencies |
| `@Module` + `@Provides` | AppModule | defines how to create objects |

---

# Full ShoppingList flow

```
  HomeView
     │  hiltViewModel() + collectAsState()
     ▼
  HomeViewModel  (@HiltViewModel + @Inject KartRepository)
     │  fetchKarts()
     ▼
  KartRepository  (@Inject FirebaseFirestore)
     │  collection("karts").whereArrayContains(...).get()
     ▼
  Firestore (cloud)
     │
     ▼  ResultWrapper<List<Kart>>
  HomeViewModel  →  _uiState  →  HomeView recomposes
```

Hilt manages all **object creation** — we only define **who needs whom**.

---

# Clean Architecture + Hilt — summary

| Layer | ShoppingList | Responsibility |
|--------|-------------|------------------|
| **View** | `HomeView`, `LoginView`, `KartView` | Compose UI, events |
| **ViewModel** | `HomeViewModel`, `LoginViewModel` | state (`StateFlow`), calls Repository |
| **Repository** | `KartRepository`, `ProductRepository`, `LoginRepository` | data source, mapping |
| **Model** | `Kart`, `Product`, `User` | data classes |
| **DI (Hilt)** | `AppModule` | wires Auth + Firestore |

Principles:
- **Single Responsibility** — each class one role
- **Dependency Inversion** — ViewModel depends on Repository, not Firebase
- **SSOT** — the Repository is the single gateway to data
- **Testability** — inject mocks via Hilt in tests

Next step: **Use Cases** (Domain layer) for more complex business logic.

