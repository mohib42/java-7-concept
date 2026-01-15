# java-7-concept
# 7 Java OOP Concepts
 

## 1. Classes and Objects
- **Class:** A blueprint or template for creating objects.  
- **Object:** An instance of a class.

```java
class Car {
    String color;
    String model;

    void drive() {
        System.out.println("The car is driving.");
    }
}

public class Main {
    public static void main(String[] args) {
        Car car1 = new Car();
        car1.color = "Red";
        car1.model = "Toyota";
        car1.drive();
    }
}
2. Encapsulation
Hiding the internal state of an object and exposing only necessary access.

Usually done using private fields with getters/setters.

java
Copy code
class Employee {
    private String name;

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}
3. Inheritance
One class inherits properties and methods from another class.

java
Copy code
class Animal { void eat() { System.out.println("Eating..."); } }
class Dog extends Animal { void bark() { System.out.println("Barking..."); } }

public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog();
        dog.eat();  // inherited
        dog.bark();
    }
}
4. Polymorphism
The same method can behave differently based on context.

Two types: Method Overloading & Method Overriding.

java
Copy code
class Calculator {
    int add(int a, int b) { return a+b; }
    double add(double a, double b) { return a+b; }
}
java
Copy code
class Animal { void sound() { System.out.println("Animal sound"); } }
class Dog extends Animal { @Override void sound() { System.out.println("Dog barks"); } }
5. Abstraction
Hiding implementation details and showing only essentials.

Achieved using abstract classes or interfaces.

java
Copy code
abstract class Animal { 
    abstract void sound(); 
    void sleep() { System.out.println("Sleeping"); } 
}
class Dog extends Animal { void sound() { System.out.println("Dog barks"); } }
java
Copy code
interface Animal { void sound(); }
class Dog implements Animal { public void sound() { System.out.println("Dog barks"); } }
6. Composition
"Has-a" relationship. One class contains another class object.

java
Copy code
class Engine { void start() { System.out.println("Engine starting..."); } }
class Car {
    private Engine engine = new Engine();
    void startCar() { engine.start(); System.out.println("Car ready"); }
}
7. Association
Defines relationships between two or more objects.

Example: One-to-Many (a Department has many Employees)

java
Copy code
class Department { String name; Department(String n) { name=n; } }
class Employee { String name; Department dept; Employee(String n, Department d){ name=n; dept=d; } 
void printDetails(){ System.out.println(name+" works in "+dept.name); } }

public class Main {
    public static void main(String[] args) {
        Department dept = new Department("IT");
        Employee e1 = new Employee("John", dept);
        Employee e2 = new Employee("Alice", dept);
        e1.printDetails(); e2.printDetails();
    }
}
