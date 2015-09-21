# Functions

A function is a set of statements that can be executed as often as needed. This is useful when you have to repeat the same operations over and over again.  Executing a function is also known as "calling" a function and "running" a function. 

```php
// calling the function say_hello
say_hello();

// creating a new function named say_hello
function say_hello(){
    echo "Hello person, how are you today?";
}
```

**Note: A function's code is not executed where it is written in the code, but rather where the function is called within the code.**

Q: What does this imply? 

> How can PHP know that a function exists if it is executed before it is defined?

A: PHP parses the file at least twice.

> The first time the server parses your PHP files, it is looking for variables, functions, and classes and preparing them. The second time the server parses your PHP it is executing the global scope .

## Types Of Functions

The significantly most common type of function is a named function.  A named function has an identifier that consists of an unbroken string of letters, numbers, and underscores. Their names are case sensitive, and can not start with a number.

Invalid function names:

* `function Some Function Name(){}` - Has spaces.
* `function some-function-name(){}` - Has a dashes. 
* `function 123_doAThing(){}` - Starts with a number.

Valid function names:

* `function Some_Function_Name(){}`
* `function someFunctionName123(){}`
* `function S0m3_Funct10nNam3(){}` - please don't name your functions like this


### Named Functions

This function is named "say_hello", accepts no parameters and returns no value.

```php
function say_hello(){
    echo "Hello";
}

say_hello();
// Hello
```

This function is named "do_some_math", accepts 2 parameters and returns their sum.

```php
function do_some_math( $a, $b ){
    $sum = $a + $b;
    
    return $sum;
}

// run our function on these arbitrary parameters
$value = do_some_math( 5, 12 );

echo $value;
// 17
```

This function is name "is_word_in_string", accepts 2 parameters, one of which provides a default value, and returns a boolean value.

```php
function is_word_in_string( $word, $string = 'a simple sentence' ){
    return (bool) stripos( $string, $word );
}

// test if the word is in the default sentence parameter value
if ( is_word_in_string( 'simple' ) ) {
    echo "the default sentence contains the word 'simple'";
}

// test if the word is not in a new provided sentence
if ( ! is_word_in_string ( 'simple', 'some other sentence' ) ){
    echo "the provided sentence does not contain the word 'simple'";
}
```

## Other Types of Functions

### Anonymous Functions

Anonymous functions are simply functions that do not have a name. Since they don't have a name, anonymous functions can not be called after their definition. Therefore, anonymous functions must be executed by some other function.

```php
function() {
	echo "Hello\n";
}
```

> Note: The above function will never be called. Poor thing.

We can use a function like array_map to execute our anonymous function.

```php
array_map( 
    function(){
        echo "Hello\n";
    }, 
    range( 1, 20 ) 
);
```

### Lambda Functions

A lambda function is a function that is assigned to a variable or used by another function.

```php
$say_hello = function( $i ){
	echo "Hello number: $i\n";
};

// is callable by another function
array_map( $say_hello, range( 1, 20 ) );

// can be called directly
$say_hello( 'One BILLION' );
```

### Closures

A Lambda function that is aware of variables outside of the scope that it creates.

```php
$name = 'Jonathan';

// create a lambda function and pull the variable $name into its scope
$say_hello = function( $i ) use ( $name ) {
	echo "Hello $name - number: $i\n";
};

array_map( $say_hello, range( 1, 20 ) );
```