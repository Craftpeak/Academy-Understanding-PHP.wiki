# Variable Scope

"Scope" is a word that describes the visibility of a PHP variable. There are two variable scopes in PHP; the global scope and function scope.

## The Global Scope

Any variable that is defined outside of a function is in the global scope. That means that it's value can be changed by any other part of the system that uses the `global` keyword. More on that soon.

```php
$name = "Jonathan";
echo $name;
// Jonathan
```

The variable `$name` is in the global scope.

## Function Scope

A variable defined with a function is in the scope of only that function. Meaning, other functions can not access its value.

```php
function do_something(){
	$name = "Jonathan";
}
echo $name;
// Warning: undefined
```

### The `global` keyword

A function can pull a global variable into its scope by using the `global` keyword and the variable.


```php
function do_something(){
  global $name; 
  echo $name;
}

$name = "Jonathan";

do_something();
// Jonathan
```

#### The value of global variables can be changed by anything

```php
function do_something(){
  global $name; 
  $name = 'Someone Else!';
}

$name = "Jonathan";
echo $name;
// Jonathan
 
do_something();

echo $name;
// Someone Else!
```

This is a bad thing. Applications that rely on global variables are much harder to maintain.

## Static Variables

A static variable is interesting in that it can exist in Function Scope, yet not lose its value when the scope has completed execution.

```php
function increment_counter(){
    static $counter = 0;
    $counter += 1;
    
    echo $counter;
}

increment_counter();
// 1
increment_counter();
// 2
increment_counter();
// 3
```

> Note that when writing a static variable the assigned value is actually only its default value.
