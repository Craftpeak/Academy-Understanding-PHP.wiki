# Introduction to PHP Variables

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
Hello World PARSE ERROR - You can't change the value of a constant -- blah blah blah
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


