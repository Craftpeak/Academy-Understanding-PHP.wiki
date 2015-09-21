# Debugging

## PHP Settings and Configuration

### php.ini

```
; any text on a line after an unquoted semicolon (;) is ignored
[php] ; section markers (text within square brackets) are also ignored
; Boolean values can be set to either:
;    true, on, yes
; or false, off, no, none

register_globals = off
track_errors = yes

; you can enclose strings in double-quotes
include_path = ".:/usr/local/lib/php"

; backslashes are treated the same as any other character
include_path = ".;c:\php\lib"

; available memory to a single executing script
memory_limit = 128M

; report all types of error messages
error_reporting = E_ALL

; show error messages
display_errors = true

; default timezone
date.timezone = America/New_York
```

### phpinfo()

Function that outputs the current PHP environment settings as HTML.

```php
<?php phpinfo(); ?>
```

![phpinfo example](http://public.daggerhart.com/images/phpinfo-example.png)

... etc

### ini_get() - Retrieve a PHP setting value

Consider that the following code displays the value of the PHP setting named "memory_limit":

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

A simple wrapper function for changing the error_reporting setting.

```php
error_reporting( E_ALL );
```

* E_ALL - Every possible kind of error
* E_ERROR - Fatal runtime error
* E_NOTICE - May indicate an error
* E_WARNING - Non-fatal error
* E_DEPRECATED - Warning about code that may not work correctly in the future

This is functionally similar to changing the ini setting like so:

```php
ini_set( 'error_reporting', E_ALL );
```

### display_errors

Display reported errors on the screen.

```php
ini_set( 'display_errors', 'On' );
```

## Debugging functions

## Simple debugging functions

* `var_dump()` - HTML output for any type of variable.
* `print_r()` - Simple text output for the values of almost variable. 
* `htmlentities()` - Escape HTML code to an HTML string.
* `func_get_args()` - Get an array of all arguments passed into the current function.
* `get_defined_vars()` - Get an array of all variables defined within the current scope.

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