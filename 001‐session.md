
# C# and .NET Basics

## Introduction to .NET

### What is .NET?
.NET is a free, open-source, cross-platform developer platform for building applications like web, mobile, desktop, games, and IoT apps. It provides libraries, APIs, and tools for development.

### Understanding the .NET Ecosystem
The .NET ecosystem consists of various components:
- **.NET Core**: A cross-platform and high-performance version of .NET.
- **ASP.NET Core**: A framework for building web applications and APIs.
- **Xamarin**: A framework for building mobile applications.
- **Entity Framework Core**: An ORM (Object-Relational Mapper) for working with databases.
- **.NET CLI**: Command Line Interface for building .NET applications.

### Differences between .NET Framework and .NET Core
- **.NET Framework**: Windows-only, used for traditional desktop and web apps.
- **.NET Core**: Cross-platform, modular, and optimized for cloud applications. It is the future of .NET development.

---

## Introduction to C#

### Variables & Data Types
In C#, every variable must have a specific type, making it strongly typed.

#### Example:
```csharp
int number = 10;
double price = 15.99;
bool isAvailable = true;
char letter = 'A';
string name = "John";
```

#### Multiple Declarations:
```csharp
int x = 10, y = 20, z = 30;
Console.WriteLine(x + y + z);  // Output: 60
```

### String Manipulation
C# provides various methods to work with strings, such as concatenation, interpolation, and formatting.

#### Example:
```csharp
string firstName = "Jane";
string lastName = "Doe";
string fullName = firstName + " " + lastName;  // Concatenation
Console.WriteLine(fullName);  // Output: Jane Doe

string greeting = $"Hello, {firstName}!";
Console.WriteLine(greeting);  // Output: Hello, Jane!

string sub = fullName.Substring(0, 4);  // Get a substring
Console.WriteLine(sub);  // Output: Jane

string replaced = fullName.Replace("Jane", "John");
Console.WriteLine(replaced);  // Output: John Doe
```

### Using the `var` Keyword
`var` allows implicit typing, where the type of the variable is inferred by the compiler.

#### Example:
```csharp
var age = 25;       // inferred as int
var name = "Alice"; // inferred as string
var price = 9.99;   // inferred as double

Console.WriteLine(age.GetType());  // Output: System.Int32
Console.WriteLine(name.GetType()); // Output: System.String
Console.WriteLine(price.GetType()); // Output: System.Double
```

### Operators
Operators allow manipulation of variables and values using arithmetic, comparison, and logical operators.

#### Arithmetic Operators:
```csharp
int a = 5, b = 3;
Console.WriteLine(a + b);  // Addition: 8
Console.WriteLine(a - b);  // Subtraction: 2
Console.WriteLine(a * b);  // Multiplication: 15
Console.WriteLine(a / b);  // Division: 1
Console.WriteLine(a % b);  // Modulus: 2
```

#### Comparison Operators:
```csharp
int x = 10, y = 5;
Console.WriteLine(x > y);  // True
Console.WriteLine(x == y); // False
Console.WriteLine(x != y); // True
```

#### Logical Operators:
```csharp
bool isTrue = true;
bool isFalse = false;
Console.WriteLine(isTrue && isFalse);  // AND: False
Console.WriteLine(isTrue || isFalse);  // OR: True
Console.WriteLine(!isTrue);            // NOT: False
```

### Conditional Statements
Conditional statements allow decision-making based on certain conditions.

#### Example:
```csharp
int age = 18;

if (age >= 18)
{
    Console.WriteLine("You are an adult.");
}
else
{
    Console.WriteLine("You are a minor.");
}

// Ternary operator
string message = age >= 18 ? "Adult" : "Minor";
Console.WriteLine(message);  // Output: Adult
```

### Loops

#### For Loop
Used for iterating a specific number of times.
```csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine(i);  // Output: 0, 1, 2, 3, 4
}
```

#### While Loop
Repeats as long as the condition is true.
```csharp
int counter = 0;
while (counter < 5)
{
    Console.WriteLine(counter);  // Output: 0, 1, 2, 3, 4
    counter++;
}
```

#### Do-While Loop
Executes the code block at least once, and then repeats while the condition is true.
```csharp
int count = 0;
do
{
    Console.WriteLine(count);  // Output: 0, 1, 2, 3, 4
    count++;
} while (count < 5);
```

#### Foreach Loop
Iterates over elements in a collection such as an array.
```csharp
string[] colors = { "Red", "Green", "Blue" };

foreach (string color in colors)
{
    Console.WriteLine(color);  // Output: Red, Green, Blue
}
```

---
