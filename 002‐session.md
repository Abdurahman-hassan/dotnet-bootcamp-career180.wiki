
# Object-Oriented Programming (OOP) with C#

## Introduction to Object-Oriented Programming (OOP)

Object-Oriented Programming (OOP) is a paradigm where programs are designed using objects and classes.
C# follows key OOP principles like:

- **Encapsulation**: Hiding the internal state and requiring all interaction to be performed through an object's methods.
- **Abstraction**: Hiding complex reality while exposing only the necessary parts.
- **Inheritance**: A way to form new classes using classes that have already been defined.
- **Polymorphism**: The ability to define one method in different ways.

---

## 1. Classes and Objects

A class is a blueprint for creating objects (instances of the class). A class defines properties and methods that its objects can have.

### Example 1: Defining a Class and Creating Objects

```csharp
public class Car
{
    public string make;
    public string model;
    public int year;

    public void DisplayInfo()
    {
        Console.WriteLine($"Car: {year} {make} {model}");
    }
}

public class Program
{
    public static void Main()
    {
        Car car1 = new Car();
        car1.make = "Toyota";
        car1.model = "Corolla";
        car1.year = 2020;

        car1.DisplayInfo();  // Output: Car: 2020 Toyota Corolla
    }
}
```

### Example 2: Using Constructors

```csharp
public class Car
{
    public string make;
    public string model;
    public int year;

    // Constructor to initialize fields
    public Car(string make, string model, int year)
    {
        this.make = make;
        this.model = model;
        this.year = year;
    }

    public void DisplayInfo()
    {
        Console.WriteLine($"Car: {year} {make} {model}");
    }
}

public class Program
{
    public static void Main()
    {
        Car car1 = new Car("Honda", "Civic", 2021);
        car1.DisplayInfo();  // Output: Car: 2021 Honda Civic
    }
}
```

---

## 2. Polymorphism (Without `override` and `virtual`)

Polymorphism allows methods to behave differently based on the input or context without explicitly using `override` and `virtual`.

### Example 1: Method Overloading

```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}

public class Program
{
    public static void Main()
    {
        Calculator calc = new Calculator();
        Console.WriteLine(calc.Add(5, 10));  // Output: 15
        Console.WriteLine(calc.Add(5.5, 10.5));  // Output: 16.0
    }
}
```

### Example 2: Using Base and Derived Classes

```csharp
public class Animal
{
    public void Speak()
    {
        Console.WriteLine("This animal makes a sound");
    }
}

public class Dog : Animal
{
    public void Speak()
    {
        Console.WriteLine("The dog barks");
    }
}

public class Program
{
    public static void Main()
    {
        Animal myDog = new Dog();
        myDog.Speak();  // Output: The dog barks
    }
}
```

---

## 3. Encapsulation and Abstraction (Without Interfaces)

Encapsulation is the process of wrapping data and methods into a single unit, while abstraction hides the complexity and only shows the essential details.

### Example 1: Encapsulation

```csharp
public class Person
{
    private string name;
    private int age;

    // Public methods to get and set the private fields
    public string GetName()
    {
        return name;
    }

    public void SetName(string value)
    {
        name = value;
    }

    public int GetAge()
    {
        return age;
    }

    public void SetAge(int value)
    {
        if (value >= 0)
        {
            age = value;
        }
    }
}

public class Program
{
    public static void Main()
    {
        Person person = new Person();
        person.SetName("John");
        person.SetAge(30);

        Console.WriteLine($"Name: {person.GetName()}, Age: {person.GetAge()}");  // Output: Name: John, Age: 30
    }
}
```

### Example 2: Abstraction with Abstract Classes

```csharp
public abstract class Shape
{
    public abstract double GetArea();
}

public class Circle : Shape
{
    private double radius;

    public Circle(double radius)
    {
        this.radius = radius;
    }

    public override double GetArea()
    {
        return Math.PI * radius * radius;
    }
}

public class Program
{
    public static void Main()
    {
        Shape circle = new Circle(5);
        Console.WriteLine($"Circle Area: {circle.GetArea()}");  // Output: Circle Area: 78.54
    }
}
```

---

## 4. Abstract Classes (Without Interfaces)

Abstract classes cannot be instantiated, and they provide a blueprint for derived classes.

### Example 1: Abstract Class with Concrete Methods

```csharp
public abstract class Animal
{
    public abstract void MakeSound();  // Abstract method

    public void Sleep()  // Concrete method
    {
        Console.WriteLine("The animal is sleeping");
    }
}

public class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("The dog barks");
    }
}

public class Program
{
    public static void Main()
    {
        Dog dog = new Dog();
        dog.MakeSound();  // Output: The dog barks
        dog.Sleep();  // Output: The animal is sleeping
    }
}
```

### Example 2: Abstract Class as a Template

```csharp
public abstract class Appliance
{
    public abstract void TurnOn();
    public abstract void TurnOff();
}

public class WashingMachine : Appliance
{
    public override void TurnOn()
    {
        Console.WriteLine("Washing machine is now ON");
    }

    public override void TurnOff()
    {
        Console.WriteLine("Washing machine is now OFF");
    }
}

public class Program
{
    public static void Main()
    {
        Appliance appliance = new WashingMachine();
        appliance.TurnOn();  // Output: Washing machine is now ON
        appliance.TurnOff();  // Output: Washing machine is now OFF
    }
}
```
