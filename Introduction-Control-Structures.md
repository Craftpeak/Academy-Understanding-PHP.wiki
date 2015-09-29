# Introduction to PHP Control Structures

## [Control Structures](http://php.net/manual/en/language.control-structures.php)

Control Structures are at the core of programming logic. They allow a script to react differently depending on what has already occurred, or based on user input, and allow the graceful handling of repetitive tasks.

### [if](http://php.net/manual/en/control-structures.if.php)

```php
if ( $my_variable == 10 ) {
  echo "The variable named my_variable is equal to 10";
}
```

### [if / else](http://php.net/manual/en/control-structures.else.php)

```php
if ( $my_variable == 10 ) {
  echo "The variable named my_variable is equal to 10";
}
else {
  echo "The variable named my_variable is not equal to 10";
}
```

### [if / else if / else](http://php.net/manual/en/control-structures.elseif.php)

```php
if ( $my_variable == 10 ) {
  echo "The variable named my_variable is equal to 10";
}
else if ( $my_variable == 15 ) {
  echo "The variable named my_variable is equal to 15";
}
else {
  echo "The variable named my_variable is not equal to 10 or 15";
}
```

### [while](http://php.net/manual/en/control-structures.while.php)

Execute the contained expression until the conditional statement is not true.

```php
$counter = 1;

while ( $counter < 5 ){
  echo "The counter is at " . $counter;
  $counter += 1;
}
```

### [foreach](http://php.net/manual/en/control-structures.foreach.php)

Execute the contained expression for every item in an array.

```php
$things = array( 'one', 'two', 'three' );

foreach( $things as $item ){
  echo "thing " . $item . "<br />";
}
// thing one
// thing two
// thing three
```

### [switch](http://php.net/manual/en/control-structures.switch.php)

Execute an expression based on the value of a single variable.

```php
$fan_speed = "medium";

switch( $fan_speed ){
    case "high":
        // this code will not execute
        echo "The fan is on high";
    break;

    case "medium":
        // this code will execute
        echo "The fan is on medium";
    break;

    case "low":
        // this code will not execute
        echo "The fan is on low";
    break;

    default:
        // (optional)
        // default executes if no other case matches

        // this code will not execute
        echo "The fan is off";
    break;
}
```

## [Comparison Operators](http://php.net/manual/en/language.operators.comparison.php)

### == (is equal to)

Test whether some value is equal to another.

```php
if ( $my_variable == 10 ) {
  echo "The variable named my_variable is equal to 10";
}
```

### != (is not equal to)

Test whether some value is not equal to another.

```php
if ( $my_variable != 10 ){
  echo "The variable named my_variable is not equal to 10";
}
```

### === (is STRICTLY equal to - identical in value and data type)

Test whether some value is equal to another, and is of the same type.

```php
$my_variable = 10; // $my_variable is a integer

// This will execute
if ( $my_variable === 10 ){
  echo "The variable named my_variable is equal to the integer 10";
}

// This will not execute, because "10" is a string
if ( $my_variable === "10" ){
  echo "The variable named my_variable is equal to the string '10'";
}

// This will execute, because "==" doesn't care if $my_variable is a string or a number
if ( $my_variable == "10" ){
  echo "The variable named my_variable is equal to 10";
}
```

### Standard Mathematical Comparison Operators

* **>** (is greater than)
* **<** (is less than)
* **>=** (is greater than or equal to)
* **<=** (is less than or equal to)

## [Logical Operators](http://php.net/manual/en/language.operators.logical.php)

### `&&` (and)

Extend a comparison statement with another expectation of truth.

_If something is true, AND another thing is true._

```php
if ( $something_is_true && $another_thing_is_true  ){
    // this will happen if both the values above are true
}
```

### `||` (or)

Extend a comparison statement with another optional truth.

_If something is true, OR another thing is true._

```php
if ( $something_is_true || $another_thing_is_true  ){
    // do something
}
```

### `!` (not)

Invert the truthiness of a value.

_If something is NOT true._ (ie, false)

```php
if ( ! $something_is_true ){
    // this code happens when the $something_is_true variable's value is false
}
```

#### It can get complicated

At some point you'll see code that contains a lot of conditions in a single expression.

```php
if ( ( ! $something_is_true  && $another_thing_is_true ) || ( ! $another_thing_is_true ) ) {
    // this code happens when
    // - something is NOT true and another thing is true
    // OR
    // - another thing is not true
}
```

> Note: Generally, having a lot of conditions in a single statement it is not considered a good way to write code. Simplify your code for readability where possible.

