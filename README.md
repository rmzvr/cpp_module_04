# C++ Module 04 – Subtype Polymorphism, Abstract Classes, and Interfaces (42 Cursus)

This repository contains solutions for **Module 04** of the 42 School C++ curriculum. This module explores the foundations of subtype polymorphism, abstract classes, and interface design in C++. All code is written in compliance with the C++98 standard as required by the curriculum, and follows best practices for memory management and object-oriented design.

## Learning Outcomes

- **Understand and apply subtype polymorphism** using virtual functions and base-class pointers.
- **Design robust class hierarchies** with abstract classes and enforce interface contracts.
- **Implement interface patterns in C++98** using pure abstract base classes.
- **Practice deep copy, resource management, and safe object destruction** in classes with dynamic memory.
- **Develop clear, maintainable, and extensible code** with polymorphic relationships.
- **Build problem-solving skills** through hands-on exercises and debugging of polymorphic behaviors.

## Educational Purpose

The main objectives of this module are:

- **Introduce runtime polymorphism and dynamic dispatch** in C++, enabling flexible design and extensibility.
- **Teach the creation and use of abstract classes** to prevent nonsensical instantiations and enforce method implementation.
- **Demonstrate interface-like design patterns** using pure abstract classes in C++98.
- **Practice resource management and deep copy semantics** to avoid memory leaks and ensure correct object copying.
- **Build foundational skills** for advanced object-oriented programming and future modules involving design patterns and the STL.

---

## Module Content and Implementation

### Exercise 00: Polymorphism

**Directory:** `ex00/`  
**Main Classes:** `Animal`, `Dog`, `Cat`, `WrongAnimal`, `WrongCat`

- **Animal** is a base class with a protected `type` attribute and a virtual `makeSound()` method.
- **Dog** and **Cat** inherit from `Animal`, set their `type` accordingly, and override `makeSound()` to provide specific output.
- **WrongAnimal** and **WrongCat** demonstrate the consequences of missing virtual methods.
- Constructors and destructors for each class display unique messages for traceability.
- Tests cover correct sound output, type reporting, and demonstrate the necessity of virtual functions for proper polymorphic behavior.

---

### Exercise 01: I Don’t Want to Set the World on Fire

**Directory:** `ex01/`  
**Main Classes:** `Brain`, `Dog`, `Cat`, `Animal`

- **Brain** is a class encapsulating an array of 100 `std::string` ideas.
- Each `Dog` and `Cat` owns a private `Brain*`, managing it with proper construction and destruction.
- Deep copy is enforced: copy operations for `Dog` and `Cat` result in distinct `Brain` objects, not shared pointers.
- The main test constructs an array of `Animal*`, half `Dog` and half `Cat`, then deletes them to verify correct destructor chaining and memory safety.
- Additional tests ensure that copies of `Dog` and `Cat` are deep, not shallow.

---

### Exercise 02: Abstract Class

**Directory:** `ex02/`  
**Main Classes:** `AAnimal`, `Dog`, `Cat`, `Brain`

- The base class is made abstract by introducing at least one pure virtual function, preventing accidental instantiation.
- All polymorphic behavior and resource management from previous exercises is retained.
- Tests confirm that base class objects cannot be instantiated, and derived classes function as expected.

---

### Exercise 03: Interface & Recap

**Directory:** `ex03/`  
**Main Classes/Interfaces:** `AMateria`, `Ice`, `Cure`, `ICharacter`, `Character`, `IMateriaSource`, `MateriaSource`

- **AMateria** is a pure abstract class (interface) for magical items ("materias"), with methods for cloning and usage.
- **Ice** and **Cure** are concrete implementations of `AMateria`, each providing type-specific behavior for cloning and usage.
- **ICharacter** is an abstract interface for game characters, supporting equipping/unequipping and using materias.
- **Character** implements `ICharacter`, managing an inventory of up to 4 materias, handling deep copy and proper resource release.
- **IMateriaSource** is an interface for a materia factory, and **MateriaSource** implements it, able to learn and create new materias by type.
- The main test scenario demonstrates equipping materias, using them on other characters, and the overall interaction between objects.

---

## How to Build and Run

Each exercise directory contains a `Makefile` for compilation.  
To build and run an exercise, for example `ex00`:

```bash
cd ex00
make
./ex00
```

Repeat for `ex01`, `ex02`, and `ex03` with their respective executables.
