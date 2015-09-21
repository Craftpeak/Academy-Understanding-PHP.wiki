# Introduction to PHP

A brief background on some programming concepts used in PHP.

## [Data Types](http://php.net/manual/en/language.types.php)

There are many types of data, but these are the ones you're most likely to use.

* **[String](http://php.net/manual/en/language.types.string.php)** - Text data
	* `"Hello World"`
* **[Boolean](http://php.net/manual/en/language.types.boolean.php)** - True or False 
	* `true`
	* `false`
* **[Integer](http://php.net/manual/en/language.types.integer.php)** - Any whole number
	* `15`
* **[Float](http://php.net/manual/en/language.types.float.php)** - Any non-integer real number
	* `1.234`
	* `1.2e3`
	* `7E-10`
* **[Array](http://php.net/manual/en/language.types.array.php)** - List (collection) of other data types.
	* `array( "Hello World", true, 15 )`

> Note: The examples below uses the PHP `echo` function. This function simply outputs data (such as text) to the screen.

## [Constants](http://php.net/manual/en/language.constants.php)

Constants are representations of various data types whose value can not change during the execution of a script or application.

We can create new constants by using the `define()` function.

```php
// define the constant "MY_CONSTANT" as having the string value of "Hello World"
define("MY_CONSTANT", "Hello World" );
```

We can later use the value of that constant, but we can not change its value. Hence the name "constant".

```php
// display the value of the constant "MY_CONSTANT"
echo MY_CONSTANT;

MY_CONSTANT = "Something New";
```

The above code will output something like:

```
Hello World FATAL ERROR - You can't change the value of a constant -- blah blah blah
```

> NOTE: Common practice is to uppercase your constant names.

## [Variables](http://php.net/manual/en/language.variables.php)

Variables are representations of a data type whose value can change during execution.

We can create new variables whenever we want. Variables are identified by the use of the `$` dollar sign.

```php
// define a new variable named "my_variable" and assign it the value of "Hello World"
$my_variable = "Hello World";

// display the value of "my_variable"
echo $my_variable;
// Hello World

// change the value of "my_variable"
$my_variable = "Something New";

// display the new value of "my_variable"
echo $my_variable;
// Something New
```

## [Assignment Operators](http://php.net/manual/en/language.operators.assignment.php)

Assignment operators change the value of a variable.

### = (equals)

Set a variable equal to a new value.
```php
$my_variable = "Some new value.";
```

### += (plus equals)

Add a numeric value to a numeric variable.

```php
$number = 15;
$number += 5;
// 20
```

### -= (minus equals)

Subtracts a numeric value from a numeric variable.

```php
$number = 15;
$number -= 5;
// 10
``` 

### .= (dot equals)

Concatenate (link together / combine) a string value to a string variable.

```php
$my_variable = "Hello World.";
$my_variable.= "How are you today?";
// Hello World.How are you today?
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

### Standard Mathematical Comparison Operators

* **>** (is greater than)
* **<** (is less than)
* **>=** (is greater than or equal to)
* **<=** (is less than or equal to)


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
$my_array = array( 'one', 'two', 'three' );

foreach( $my_array as $item ){
  echo "item " . $item . "<br />";
}
// item one
// item two
// item three 
```

### [switch](http://php.net/manual/en/control-structures.switch.php)

Execute an expression based on the value of a single variable.

```php
$variable = "some value";

switch( $variable ){
    case "wrong value":
        // this code will not execute
    break;

    case "some value":
        // this code will execute
        echo "Hello Switch";
    break;
    
    default:
        // (optional)
        // default executes if no other case matches
    break;
}
```

### include(), include_once(), require() and require_once()

The four following functions perform the same tasks, but with slightly different results.

* **[include()](http://php.net/manual/en/function.include.php)** - Execute another PHP file when called.
* **[include_once()](http://php.net/manual/en/function.include-once.php)** - Execute another PHP file when called, but only if this file has never been called before.
* **[require()](http://php.net/manual/en/function.require.php)** - Execute another PHP file when called. Stop the entire application if the file does not exist, and throw an error.
* **[require_once()](http://php.net/manual/en/function.require-once.php)** - Execute another PHP file when called, and but only if this file has never been called before.

The main difference in these functions is in how they are used by an application. Consider an application that gets content from a database, and displays it as a list on the page.

1. We need to make sure we always have the functions we need to access the database connection. But, since defining the same function more than once will throw an error, we require it once: `require_once( 'my-database-functions.php' );`.
1. When we get the data back from the database, we want to loop through all the rows retrieved and include a template for each one. We might do that like so: `include( 'my-data-list-item-template.php' );`

```php
require_once( 'my-database-functions.php' );

$rows_of_data = do_something_to_get_data_from_database();

foreach ( $rows_of_data as $row ){
  include( 'my-data-list-item-template.php' );
}
```

This example is a bit contrived, but should help illustrate why you may choose to use `require` vs `include`, and whether or not you should only do it `_once`.

### Include Path

Absolute vs Relative - [Magic](http://php.net/manual/en/language.constants.predefined.php): \__DIR__, \__FILE__

Good practice:

```php
define( 'APP_PATH', __DIR__ );
```

## [Functions](http://php.net/manual/en/language.functions.php)

Functions are containers for statements and expressions.

### Function Types

Broadly speaking, there are two types of functions; those that return a value to the caller, and those that don't.

#### void

Functions that do not return a value. These functions tend to change something about the application from within.

```php
function say_hello(){
  echo "Hello World";
}

say_hello();
// Hello World
```

#### [return](http://php.net/manual/en/function.return.php)

Using the `return` keyword, a function can send a value back to the place in the application where it was called.
This is generally the most preferred way of writing functions.

```php
function get_hello_text(){
  return "Hello World";
}

$my_variable = get_hello_text();
echo $my_variable;
// Hello World
```

### [Function Arguments](http://php.net/manual/en/functions.arguments.php)

Functions can be written to take any number of arguments in the form of variables.

```php
function say_hello_to( $name ){
  echo "Hello " . $name;
}

say_hello_to( "Jonathan" );
// Hello Jonathan
```

A two parameter function that returns the results.

```php
function add_numbers( $x, $y ){
  return $x + $y;
}

$result = add_numbers( 2, 15 );
echo $result;
// 17
```

#### Example function

Pythagorean theorem as a PHP function.

```php

/* Solve for c:
 *
 *   |\
 * a | \  c = ?
 *   |  \
 *   -----
 *     b
 */
function get_hypotenuse( $a, $b ){
  // a squared plus b square equals c squared
  $c_squared = ( $a * $a ) + ( $b * $b );

  // return the square root of c_squared using the sqrt() function
  return sqrt( $c_squared );
}

// where a is 3 and b is 4
$length_of_c = get_hypotenuse( 3, 4 );
echo $length_of_c;
// 5
```
