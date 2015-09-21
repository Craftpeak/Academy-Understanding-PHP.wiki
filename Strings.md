# About Strings

Strings are text data. That is a pretty broad definition. 

How about, "a series of characters where a character is the same as a byte". 

Now we're talking. We all know what a byte is.  We purchase them by the billions and trillions every time we buy a computer.  We're talking about memory. More on this later.

```php
echo "Hello World";
```

### All Shapes and Sizes 

Strings come in all shapes and sizes. They can be:

* As simple as a single letter of the alphabet.
* As complex as another coding language.
* As small as zero bytes.
* As large as two gigabytes.

```php
$a = 'a';
// $a = 1 byte

$b = '<h2>This H2 is a String</h2>';
// This string has HTML in it, and is 28 bytes

$c = '';
// $c = 0 bytes

for( $i = 0; $i < 2000000000; $i++ ) {
  $c.= 'c';
}
// $c = 2000000000 bytes
```

## Ways of the String

We can define strings in multiple ways, but the most common way is to use quotation marks.

### Single Quotes vs Double Quotes

```php
$var1 = 'This string was made using single quotes.';

$var2 = "This string was made using double quotes.";
```

What's the difference? Well, the answer is in how PHP treats that string.

> Unlike the double-quoted [strings] variables and escape sequences for special characters will not be expanded when they occur in single quoted strings.

Okay, so what does that really mean?

#### Double Quotes

When using double quotes for your strings, PHP will process (expand) variables in place, as well as allow braces to be used to escape the string for more complex statements.

Expanding a variable within the string:

```php
$name = 'Jonathan';

echo "My name is $name.";
// My name is Jonathan.
```

Escaping the string for a more complex statement:

```php
echo "My name is {${$person->getName()}}";
// My name is Jonathan
```

Double quotes can safely contain single quotes:

```php
$header = "<h1 class='page-title'>About Me</h1>";
```

Double quotes will interpret more special characters:
```php
echo "This is line 1\nThis is line 2\nThis is line 3.";
```
```
This is line 1
This is line 2
This is line 3
```

#### Single Quotes

Does not expand variables within the string:

```php
$name = 'Jonathan';

echo 'My name is $name.';
// My name is $name.
```

Does not interpret some special characters:

```php
echo 'This is line 1\nThis is line 2\nThis is line 3.';
```
```
This is line 1\nThis is line 2\nThis is line 3
```

### Heredocs

Another way to define a string is to use a what is called a Heredoc:

```php
echo <<<MY_HERE_DOC
My friend said, "What's happening?"
MY_HERE_DOC;
// My friend said, "What's happening?"
```

## Concatenation

Combining two ore more strings together is call concatenation. It is done by placing a period between the strings.

Strings made in any way can be concatenated together.

```php
echo "This sentence " . 'is made up of ' . "many strings " . ' concatenated.';
// This sentence is made up of many strings concatenated.
```

When concatenating a string onto a string variable, you use the `.=` (period equal) assignment operator.

```php
$b = 'concatenated.';

$a = "This sentence ";
$a.= 'is made up of ';
$a.= "many strings ";
$a.= $b;
// This sentence is made up of many strings concatenated.
```

## Loading Files As Strings

The `file_get_contents()` function will return the contents of a file as a string.

```php
$variable = file_get_contents( '/path/to/some/file.txt' );
```

> Note: This is not the same as `include()`, as the contents of the file will not be processed by PHP.

## Buffering Output to a String

One trick for getting complex HTML output into a string is to create an output buffer using the `ob_start();` function. You then retrieve the value of the buffer, and clear the buffer, using `ob_get_clean();`.

```php
// start a buffer so that none of the below output goes to the screen.
ob_start();
?>
<img class="gigantic" src="under-construction.gif">
<h1 class="page-title">This is a great webpage</h1>
<p>You just came to the best webzone in the world!</p>
<p style="color: red;">Sign my guestbook, and be sure to visit the other sites in my webring!</p>
<?php

// set the variable $page to the contents of the current buffer
$page = ob_get_clean();

echo $page;
// sends the above HTML to the screen
```

## Useful String Related Functions

* **strlen()** - The number of characters in a string.
```php
echo strlen( "What a lovely day!" );
// 18
```
* **str_replace()** - Replace instances of one string with another, found within a third string.
```php
$sentence = 'This is a long sentence.';
echo str_replace( 'long', 'short', $sentence );
// This is a short sentence.
```
* **substr()** - Get a part of the given string.
```php
echo substr('There is only room in this town for one of us.', 0, 5);
// There
```
* **strpos()** & **stripos()** - Return the position of the given string if found within a second string.
```php
$sentence = "What a lovely day!";

echo strpos( $sentence, "lovely" );
// 7
```
> Note: If the word is found at the very beginning of the string, the position will be zero.

* **strtolower()** & **strtoupper()** - Used to lower case and upper case a string respectively.
```php
$name = "Jonathan";

echo strtolower( $name );
// jonathan

echo strtoupper( $name );
// JONATHAN
```

## PHP Magic: Strings

There are multiple useful "magic" constants available in PHP. Some of the most useful are:

* \__FILE__ - The absolute path to the current file.
* \__DIR__ - The absolute path to the current directory.


 


