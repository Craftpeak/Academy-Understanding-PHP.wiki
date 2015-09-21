# Reading and Writing PHP Code

Reading PHP code can be tricky some times, as people tend to write it in a lot of different ways. Being meant for templates and scripts originally, it can often contain HTML, CSS and Javascript mixed into it.

Writing PHP can also be a bit tricky, because soon you too will find yourself mixing it along with HTML. But that's okay. 

The key to writing clean code is to pick (or make) a style and stick with it. If you Google "PHP style guide", you'll find plenty of options to get ideas from.

**Best practice**: Use the appropriate style for the project. When writing WordPress themes, you follow the WordPress style guide, and the same applies to other frameworks or projects. 


## Spaces and Blank Lines

Like HTML and CSS, extra spaces and blank lines are ignored.

```php
$favorite_fruits=array('Joe'=>'apples','Jim'=>'watermelon','Jane'=>'mango');
```
is the same as

```php
$favorite_fruits = array ( 
    'Joe' => 'apples',    
    'Jim'=>'watermelon',     
    'Jane'=>'mango'     
);
```

## Variable and Function names

There are a few different ways people name their variables and functions. Often a code style guide will tell you how a project recommends you name your variables and functions, but ultimately the decision is up to you.

* **Underscore between words** - `$my_first_name`, `get_first_name()`
* **Camel Case** - `$myFirstName`, `getFirstName()`

## Open and Close PHP tags

Since we're going to mix our PHP code in with other languages, we need a way to tell the server to process a group of text as PHP. 

"Opening" PHP means that we are telling the server to process the next chunk of text as PHP code. Generally speaking, it's the very first thing you do at the top of any file in a PHP project.  The exception being some sort of template file.

Open and close PHP tags:

* `<?php` - Open PHP. This is the most backwards-compatible version of the opening tags.
* `<?` - Open, shorthand
* `<?=` - Open and echo a variable or expression.
* `?>` - Close

Example:

```php
PHP is not processing this text. I have not yet used the open PHP tag.
<?php
// now PHP is processing

$name = "Jonathan";
?>
We're out of PHP again.
We can use PHP whenever we want, by opening and closing the tags as needed.

My name is <?php echo $name; ?>.

The above sentence will say, "My name is Jonathan."
```

## Comments

Comments are a very useful tool in any programming language. Since systems and applications can be very complicated, it's best to leave notes throughout your code for yourself and other developers to read.

Three types of comments:

* **Single Line** - Use two forward slashes per line
```php
// This is a single line comment
```
* **Multiple Lines** - Open an multiline comment with `/*`, and close it with `*/`.
```php
/*
This comment spans
multiple lines.
?><strong>Even this HTML is commented out</strong><?php
*/
```
* **Docblocks** - Open with `/**`, and close with `*/`. Every line is preceded by ` *`.
```php
/**
 * This is a docblock comment. You tend to see them at the
 * top of functions, as their purpose is be a formal description.
 */
```
Another docblock, with tags that act as an API for IDEs and documentation generators:
```php
/**
 * Get the result of adding two numbers together.
 * 
 * @param int $a - First number to add
 * @param int $b - Second number to add
 * 
 * @return int - Total of the two given numbers
 */
function do_the_math( $a, $b ){
	return $a + $b;
}
```

### Good Comments

A good code comment doesn't necessarily describe what is happening, so much as what was intended. 

Bad Comment:

```php
// if player is number 1
if ( $player == 1 ){
	// administer the game settings.
}
```

Yeah buddy, I can see that. This doesn't help me debug a problem later.

> Note, I'm guilty of these kinds of comments.

Better Comment:
```php
// only let the game owner administer game settings
if ( $player == 1 ) {
	// administer the game settings.
}
```

This second comment is better because it describes the intent behind the code. Now I can better determine if this code is related to the problem I'm debugging.

## Extra: Alternate Syntax For Control Structures

Instead of braces `{ }`, control structures can also be written as a colon `:` and an `endstatementtype;`.

This syntax is most commonly seen in template files (files with a mixture of php and html).

### if / else if / else
```php
if ( $something ) :
    // ...
endif;
```

```php
<?php if ( $something ) : ?>
    <b>1</b>
<?php else if ( $something_else ) : ?>
    <b>2</b>
<?php else : ?>
    <b>3</b>
<?php endif; ?>
```

### Also applies to foreach, while, for, and switch

while

```php
<?php while( something_is_happening() ) : ?>
    output some text
<?php endwhile; ?>
```

foreach

```php
foreach ( $list as $item ) :
    echo $item;
endforeach;
```

switch

```php
switch( $something ) :
    case true:
        break;
    
    default:
        break;
endswitch;
```

## Extra: Structures Without Braces

Simple control structures can also be written without braces. But only one line of code beneath the keyword will be considered part of the statement.

Often, the following single line of code will be indented, to imply that it belongs to the control structure.

This:

```php
if ( $something )
    echo "This will only happen if \$something is truthy".
```

is equivalent to this:

```php
if ( $something ) {
    echo "This will only happen if \$something is truthy".
}
```

Only the immediate following line of code is within the control structure.

```php
if ( $something )
echo "This will only happen if \$something is truthy";
echo "This will happen every time";
```

More examples:

foreach

```php
foreach ( $a as $k => $v ) 
    echo $v;
```

while

```php
$i = 0;

while ( $i < 10 ) 
    echo $i++;
```
