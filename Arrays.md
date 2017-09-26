# About Arrays

An array is a list of other data. 

```php
$favorite_games = array(
  "D&D",
  "X-COM",
  "Sentinels",
);
```

As with all good lists, each item in the list has an index, or a "key", that uniquely identifies the item.

When creating or modifying an array, you can specify the index for any given item. 

```php
$favorite_games = array(
  0 => "D&D",
  1 => "X-COM",
  2 => "Sentinels",
);
```

If you do not specify an index for an item in the array, PHP will automatically assign the next unused index. **Automatically assigned numerical indexes will start at zero**.

> The two above arrays are equivalent. 

## Accessing Items In An Array

Since all items in an array have a unique index, we can easily get any item from the array by using its index.


```php
echo $favorite_games[0];
// D&D

echo $favorite_games[2];
// Sentinels
```

## Associative Arrays

An array item index can be a string. An array whose rows are indexed by strings is called an Associative Array, and the indexes are commonly called "keys".

```php
$favorite_games = array(
  'rpg' => "D&D",
  'video game' => "X-COM",
  'board game' => "Sentinels",
);
```

Associative arrays are very useful when you are using arrays to hold contextual data.

Values of an associative array item can also be accessed with their unique index.

```php
echo $favorite_games['video game'];
// X-COM
```

> Note: Items in an array are commonly called Key-Value Pairs.

Since array indexes are just strings or numbers, we can use a variable to access their values as well.

```php
$key = 'board game';

echo $favorite_games[ $key ];
// Sentinels
```

## Adding, Removing and Modifying Items in an Array

Often you'll find yourself wanting to modify an item in an array.  That is simply done by accessing the item you want to modify with its key, then assigning a new value.

```php
$favorite_games['rpg'] = 'Fate';
```

Just like a normal variable. No problems there.

### Adding Items to an Array

With both numerical and associative arrays, you can add a new item by assigning a new key-value pair.

```php
$animals = array( "birds", "bears", "turtles" );
$animals[3] = 'tigers';
// added a new item to the $animals array with an index of 3

$favorite_games['sport'] = 'Golf';
// added a new item to the $favorite_games array with an index of 'sport'
```

With a numerical array, you can also add a new item to the array by providing no new index at all, or by using the `array_push()` function.

```php
$animals[] = 'bats';

array_push( $animals, 'dogs' );
// The $animals array now contains: birds, bears, turtles, tigers, bats, and dogs.
```

### Removing Items from an Array

When you know the index of the item you want to remove, removing it is easy. You use the `unset()` function on the specific item that is to be removed.

```php
unset( $favorite_games['sport'] );

unset( $animals[3], $animals[4], $animals[5] );
```

The function `array_pop()` will remove and return the last item in an array. And the function `array_shift()` will remove and return the first item in an array.

```php
$animals = array( 'birds', 'bears', 'turtles' );

$first = array_shift( $animals );
$last = array_pop( $animals );

echo $first;
// birds

echo $last;
// turtles

print_r( $animals );
// Array( [0] => bears )
```

> Note: When array_shift() was used, the indexes for the items in the array were reset. "bears" is now at index zero.

## Loops

When we need to access a lot, or all, of the items of data in an array, we often want to loop through the items.  

There are multiple ways to loop through items.

* **Foreach** - `foreach( $array as $index => $item )`
	* Loop through each item in an array, and evaluate the contained statement.
* **While** - `while( $something_is_true )`
	* Until the given expression is false, evaluate the contained statement.
* **For** - `for( $i = 0; $i < count( $array ); $i++ )`
	* Until the second expression is false, evaluate the contained statement.

Whew, that seems complex. Let's just take them one at a time.

### foreach

A Foreach loop iterates over every item in an array. `foreach( $array as $index => $item ){}`

This is useful when your goal involves finding or displaying items in the list.

```php
$animals = array( "birds", "bears", "turtles" );

foreach( $animals as $index => $animal ) {
  echo "$index: I like $animal.\n";
}
```
```
0: I like birds.
1: I like bears.
2: I like turtles.
```

When writing a foreach loop, you can decide what the index and value variables are called within the loop statement.

```php
foreach( $animals as $number => $animal_name ) { ... }
foreach( $animals as $key => $value ) { ... }
```

This last example that uses `$key => $value` is very common. But when writing your own loops, I encourage you to use variable names that better describe the data.

Additionally, the use of the $index as a variable within the statement is completely optional. This is a perfectly valid loop: 
```php
foreach( $animals as $animal ) { ... }
```

> Note: Foreach loops tend to be the easiest and most common way to loop through arrays.

### while

A While loop continues until the given expression is false.
`while( given expression ){}`

This is useful when your goal is not tied to the contents of the list, but it is tied to another factor.

```php
$counter = 0;

while( $counter < 100 ){
	echo $counter;
	$counter += 1;
}
// Shows all numbers between 0 - 99
```

### for

A For loop is similar to a while loop in that it executes until the second expression is false.  `for( expression1; expression2; expression3 ){}`

This can be useful for looping through a numerically index arrays, or creating more complex loops.

```php
$animals = array( "birds", "bears", "turtles" );
$total_animals = count( $animals );

for( $index = 0; $index < $total_animals; $index++ ) {
  echo "Item $index is {$animals[ $index ]}.\n";
}
```
```
Item 0 is birds.
Item 1 is bears.
Item 2 is turtles.
```

In the wild, you'll find that most people name their $index variable the letter `i` for brevity.

```php
for( $i = 0; $i < $total_animals; $i++ ) {
  echo $animals[ $i ];
}
//birdsbearsturtles
```

## Multidimensional Arrays

Remember when I said that arrays are made of other data? Well, that "other" data can be arrays themselves.

When an array contains other arrays, it is called a multidimensional array.

```php
$favorite_games = array(
	'rpg' => array(
		'name' => 'Dungeons & Dragons',
		'release_date' => '1974',
		'description' => 'Fun times.',
	),
	'video game' => array(
		'name' => 'X-COM',
		'release_date' => '2012',
		'description' => 'Very difficult.',
	),
	'board game' => array(
		'name' => 'Sentinels',
		'release_date' => '2011',
		'description' => 'Co-op superheroes.',
	),
);
```

This example should give you a  good insight into why you might want to use a multidimensional array. We can now store significantly more, and better, data.

### Accessing Multidimensional Values

To access data deep within the multidimensional array, it is very much like accessing data in an array normally. 

```php
echo $favorite_games['video game']['description'];
// Very difficult.
```

Another example:

```php
<div>
	<h3><?php echo $favorite_games['rpg']['name']; ?></h3>
	<small><?php echo $favorite_games['rpg']['release_date']; ?></small>
	<p><?php echo $favorite_games['rpg']['description']; ?></p>
</div>
```

> Nice.
 
### Looping Through Multidimensional Arrays

There is no secret to looping through multidimensional arrays, but here is a little advice.  Name your variables well.

```php
foreach( $favorite_games as $type => $game ) {
	// $type is the index of the $game array
	echo "My favorite $type game is {$game['name']}.\n"; 
}
```
```
My favorite rpg is Dungeons & Dragons.
My favorite video game is X-COM.
My favorite board game is Sentinels.
```

> Note: The names of the key and value variables is completely up to you.

Well that was pretty painless. Let's take it one step further.

We're going to create a loop inside of a loop, because we're monsters.

Consider this: 

```php
$favorite_games = array(
	'rpgs' => array(
		array(
			'name' => 'Dungeons & Dragons',
			'release_date' => '1974',
			'description' => 'Fun times.',
		),
		array(
			'name' => 'Fate',
			'release_date' => '2003',
			'description' => 'Flexible, story-driven.',
		),
	),
	'video games' => array(
		array(
			'name' => 'X-COM',
			'release_date' => '2012',
			'description' => 'Very difficult.',
		),
	),
);
```

Above we have an array named $favorite_games, and it is full of arrays. Those arrays contain within them... other arrays.

Conceptually this is simply. We have a list of favorite games that has been categorized by the game type. 

Both D&D and Fate are role playing games, so they are within the 'rpg' array. The only video game in my array of "video games" is X-COM.

```php
// loop through all the game types
foreach( $favorite_games as $type => $games ) {
	
	echo "My favorite $type:\n";

	// loop through each game of this game type
	foreach( $games as $game ) {
	
		echo "- {$game['name']} - {$game['release_date']}\n";

	}
}
```
```
My favorite rpgs:
- Dungeons & Dragons - 1974
- Fate - 2003
My favorite video games:
- X-COM - 2012
```

## Useful Functions

* **array_search()** - Find the key for a given value within the array.
* **in_array()** - Determine if a value exists within an array. 
* **array_keys()** - Return the keys of the given array as a new array with numerical indexes.
* **array_values()** - Return the values of the given array as a new array with numerical indexes.