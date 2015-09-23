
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
