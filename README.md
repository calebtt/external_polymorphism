# external_polymorphism

A small C++ example of the "external polymorphism" design pattern, based on Klaus Iglberger's book and conference talks.

## What it shows

- `ShapeConcept` is a small abstract interface (`doAction()`).
- `ShapeModel<ShapeT>` implements it for any shape type and holds a draw strategy as a `std::function`, so plain data classes like `Circle` don't need to inherit from anything.
- Instances of different shape types can then be stored and used polymorphically through `std::unique_ptr<ShapeConcept>`.

## Tech stack

C++ (templates, `std::function`, smart pointers). Visual Studio project; the single source file is `external_polymorphism_pattern/external_polymorphism_pattern.cpp`.

## Build and run

Open `external_polymorphism_pattern.sln` in Visual Studio, or compile the single file with any C++17 compiler:

```bash
g++ -std=c++17 external_polymorphism_pattern/external_polymorphism_pattern.cpp -o external_polymorphism && ./external_polymorphism
```

## Status

Learning example, complete as written.
