# Debugging

## PHP Settings and Configuration

### phpinfo()

Function that outputs the current PHP environment settings as HTML.

```php
<?php phpinfo(); ?>
```

![phpinfo example](https://public.daggerhart.com/images/phpinfo-example.png)

... and a whole lot more.

### ini_get() - Retrieve a PHP setting value

Consider that the following code display the value of the PHP setting named "memory_limit":

```php
echo ini_get( 'memory_limit' );
// 128M
```

### ini_set() - Changing PHP settings on the fly

The following code will change the PHP memory_limit to 192 Megabytes

```php
ini_set( 'memory_limit', '192M' );

echo ini_get( 'memory_limit' );
// 192M

```

## Errors

White screens can be debugged but changing the visibility of errors.

### error_reporting()

```php
error_reporting( E_ALL );
```

* E_ALL
* E_NOTICE
* E_WARNING
* E_DEPRECATED

### display_errors

```php
ini_set( 'display_errors', 'On' );
```

## Debugging functions

### var_dump() & print_r()



### debug_backtrace()

Returns an array containing data about the current execution path.

```php
// ... a lot of stuff is happening
var_dump( debug_backtrace() );
```

```
array (size=2)
  0 =>
    array (size=4)
      'file' => string '/var/www/html/academy.dev/www/Understanding-PHP/temp.php' (length=56)
      'line' => int 8
      'function' => string 'whatwhat' (length=8)
      'args' =>
        array (size=0)
          empty
  1 =>
    array (size=7)
      'file' => string '/var/www/html/academy.dev/www/Understanding-PHP/temp.php' (length=56)
      'line' => int 18
      'function' => string 'someMethod' (length=10)
      'class' => string 'SomeClass' (length=9)
      'object' =>
        object(SomeClass)[1]
      'type' => string '->' (length=2)
      'args' =>
        array (size=0)
          empty
```

## Common Problems

### include path

Recommendation: Avoid include path problems by using magic absolute paths.
```php
$path = __DIR__ . 'some-file.php';
```

### Headers already sent

This error will normally tell you where the problem is:

```
Warning: Cannot modify header information - headers already sent by (output started at /var/www/html/auth.php:52) in /var/www/html/index.php on line 100
```

## Simple debugging functions

* var_dump()
* print_r()
* htmlentities()
* func_get_args()
* get_defined_vars()

## Kitchen Sink Debugging

```php
/**
 * Display the given value as HTML
 *
 * @param $value (mixed)   The value to debug
 * @param $echo (bool)     Whether or not the echo the debug out immediately
 *
 * @return void|string
 */
function __d( $value, $echo = true ){
    // remember the original values before changing them
    $error_reporting = error_reporting();
    $display_errors = ini_get( 'display_errors' );

    // change the settings to show all errors
    error_reporting( E_ALL );
    ini_set( 'display_errors', 'On' );

    // buffer the output so that we can return it if desired
    ob_start();
        var_dump( $value );
    $output = ob_get_clean();

    // set the error reporting back to its original values
    error_reporting( $error_reporting );
    ini_set( 'display_errors', $display_errors );

    // handle the output
    if ( $echo ) {
        echo $output;
    }
    else {
        return $output;
    }
}
```