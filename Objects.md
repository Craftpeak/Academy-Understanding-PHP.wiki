# Objects

This section is to give you an overview of most basic aspects of objects.

Objects are a way of encapsulating or compartmentalizing variables and functions to keep them from conflicting with or overwriting other variables and functions that may be used in your script.

Object-oriented programming (OOP) is a programming paradigm based on the concept of "objects". In OOP programming, programs are designed by making them out of objects that interact with one another. 
 

An object starts with a class. A class may contain it's own constants, variables (called "properties"), and functions (called "methods").

**Simple Class definition:**

```php
class Vehicle
{
    // property declaration
    public $wheels = 4;

    // method declaration
    public function getWheels() {
        return $this->wheels;
    }
}
```

## new

To create an instance of a class, the **new** keyword must be used.

Example #3 Creating an instance

```php
$car = new Vehicle();
echo $car->getWheels();
// prints 4

$bike = new Vehicle();
$bike->wheels = 2;
echo $bike->getWheels();
// prints 2
```



