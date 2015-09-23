
## Advanced: Other Types of Functions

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
