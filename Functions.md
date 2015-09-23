# [Functions](http://php.net/manual/en/language.functions.php)

Functions are containers for statements and expressions that can be executed as often as needed. This is useful when you have to repeat the same operations over and over again.  Executing a function is also known as "calling" a function and "running" a function. 

**A function's code is not executed where it is written in the code, but rather where the function is called within the code.**

General syntax:

```
function identifier( arguments ) {
    function body
}
```

* `function` - Keyword required for defining a function
* `identifier` - The name of the function
* `arguments` - Values passed into the function
* `function body` - The statements and expressions this function executes
  
### Function Name / Identifier

The significantly most common way to define a function is a **named function**.  A **named function** has an identifier that consists of an unbroken string of letters, numbers, and underscores. Their names are case sensitive, and can not start with a number.

Invalid function names:

* `function Some Function Name(){}` - Has spaces.
* `function some-function-name(){}` - Has a dashes. 
* `function 123_doAThing(){}` - Starts with a number.

Valid function names:

* `function Some_Function_Name(){}`
* `function someFunctionName123(){}`
* `function S0m3_Funct10nNam3(){}` - please don't name your functions like this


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

echo get_hello_text();
// Hello World
```

> Note: It is much easier to debug functions with return values, than those that change the system from within.

### [Function Arguments](http://php.net/manual/en/functions.arguments.php)

Functions can be written to take any number of arguments in the form of variables.

Arguments (sometimes called parameters) are a variable that represents a value within the scope of the function.

```php
function say_hello_to( $name ){
  echo "Hello " . $name;
}

say_hello_to( "Jonathan" );
// Hello Jonathan

$name = "Kimberly";
say_hello_to( $name );
// Hello Kimberly
```

A two argument function that returns the results.

```php
function add_numbers( $x, $y ){
  return $x + $y;
}

$result = add_numbers( 2, 15 );
echo $result;
// 17
```

Often function arguments are required. If you execute a function that has a parameter and don't provide a value, a PHP Warning will trigger.

```php
function add_numbers( $x, $y ){}

add_numbers( 5 );
```

The above code will generate an error similar to this:
 
`Missing argument 2 for add_numbers() ..`.


### Default Argument Values

An Argument can have a default value, making it optional. 

```php
function say_hello( $to = 'World!' ){
    echo "Hello $to";
}

say_hello();
// Hello World!

say_hello( "Jonathan" );
// Hello Jonathan
```

Default values can be really useful when dealing with a function that gets executed a lot with slight variations.

**Note:** Not every function argument should have a default value. When writing a function, consider which arguments are required and which are optional. But, don't worry about it too much; after using a function many times, the optional arguments will probably become apparent.

### Arguments By Reference

An argument passed by reference is not limited to the current scope of the function. So far we have not written any functions that pass an argument by reference.

The following function **does not** pass the argument `$array` by reference, so it cannot modify the value of the `$my_custom_array` variable;
 
```php
function modify_this_array( $array ){
    $array[] = 'Second Value';
}

$my_custom_array = array( 'First Value' );
modify_this_array( $my_custom_array );

print_r( $my_custom_array );
// Array ( 0 => First Value )
```

To pass an argument by reference, we use the ampersand symbol (`&`) at the beginning of the argument, like so: `&$something`.

```php
function modify_this_array( &$array ){
    $array[] = 'Second Value';
}

$my_custom_array = array( 'First Value' );
modify_this_array( $my_custom_array );

print_r( $my_custom_array );
```

Now original `$my_custom_array` variable has been modified.

```
Array ( 
    0 => First Value 
    1 => Second Value
)
```

Arguments passed by reference are generally found in void functions, as they follow the convention of "modifying the system from within".


#### Side-note: PHP Parsing 

Remember: **A function's code is not executed where it is written in the code, but rather where the function is called within the code.**

```php
// calling the function say_hello
say_hello();

// creating a new function named say_hello
function say_hello(){
    echo "Hello person, how are you today?";
}
```

**The above code works.**

Q: What does this imply? 

> How can PHP know that a function exists if it is executed before it is defined?

A: PHP parses the file at least twice.

> The first time the server parses your PHP files, it is looking for variables, functions, and classes and preparing them. The second time the server parses your PHP it is executing the global scope .


## Everyday PHP functions

These are functions you'll will see and use a lot.

* `isset()` - Determine if a variable exists.
* `empty()` - Determine if a variable's value is "falsey". 
* `is_string()` - Determine if a value is a string.
* `is_array()` - Determine if a value is an array. 
* `is_numeric()` - Determine if a value is an integer or float. 
* `explode()` - Create an array from a string using a delimiter.

```php
$my_var = 0;
if ( isset( $my_var ) ){
    echo "this happens because the variable exists.<br>";
}

if ( empty( $my_var ) ) {
    echo "this happens because zero is falsey.<br>";
}

if ( is_numeric( $my_var ) ) {
    echo "this happens because zero is numeric.<br>";
}

if ( is_string( $my_var ) ) {
    echo "this will not happen because zero is not a string.<br>";
}

if ( is_array( $my_var ) ) {
    echo "this will not happen because zero is not an array.<br>";
}
```

### include(), include_once(), require() and require_once()

The four following functions perform the same tasks, but with slightly different results.

* **[include()](http://php.net/manual/en/function.include.php)** - Execute another PHP file when called.
* **[include_once()](http://php.net/manual/en/function.include-once.php)** - Execute another PHP file when called, but only if this file has never been called before.
* **[require()](http://php.net/manual/en/function.require.php)** - Execute another PHP file when called. Stop the entire application if the file does not exist, and throw an error.
* **[require_once()](http://php.net/manual/en/function.require-once.php)** - Execute another PHP file when called, and but only if this file has never been called before.

The main difference in these functions is in how they are used by an application. Consider an application that gets content from a database, and displays it as a list on the page.

1. We need to make sure we always have the functions necessary to access the database connection. But, since defining the same function more than once will throw an error, we require it once: `require_once( 'my-database-functions.php' );`.
1. When we get the data back from the database, we want to loop through all the rows retrieved and include a template for each one. We might do that like so: `include( 'my-data-list-item-template.php' );`

```php
require_once( 'my-database-functions.php' );

$rows_of_data = do_something_to_get_data_from_database();

foreach ( $rows_of_data as $row ){
  include( 'my-data-item-template.php' );
}
```

This example is a bit contrived, but should help illustrate why you may choose to use `require` vs `include`, and whether or not you should only do it `_once`.


#### Example: Pythagorean theorem as a PHP function

```php
/* Solve for c:
 *
 *   |\
 * a | \  c = ?
 *   |  \
 *   -----
 *     b
 * 
 * "a" squared plus "b" square equals "c" squared
 */
function get_hypotenuse( $a, $b ){
  $c_squared = ( $a * $a ) + ( $b * $b );

  return sqrt( $c_squared );
}

// where a is 3 and b is 4
$length_of_c = get_hypotenuse( 3, 4 );
echo $length_of_c;
// 5
```