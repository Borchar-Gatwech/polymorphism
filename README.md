
# polymorphism
# Vehicle Polymorphism Example 🚗✈️🚤

This project demonstrates **polymorphism** in Python OOP, where different classes implement the same method (`move()`) but with different behaviors.

## Concept
- **Polymorphism** allows different objects to use the same method name but perform different actions.
- In this example:
  - `Car.move()` → prints **Driving 🚗**
  - `Plane.move()` → prints **Flying ✈️**
  - `Boat.move()` → prints **Sailing 🚤**

## Code Example
```python
class Car:
    def move(self):
        print("Driving 🚗")

class Plane:
    def move(self):
        print("Flying ✈️")

class Boat:
    def move(self):
        print("Sailing 🚤")

# Polymorphism in action
vehicles = [Car(), Plane(), Boat()]

for v in vehicles:
    v.move()

