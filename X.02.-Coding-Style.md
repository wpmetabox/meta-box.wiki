The purpose of this document is to show contributors how the meta box class is written and should be extended. The idea behind this is _not_ to keep file sizes small, but to have files that are as _easily & fast_ readable as possible. So everybody who wants to understand the logic behind it or wants to contribute some bits to the code has nothing in her/his way.

### 1. Tabs, not Spaces

Please, _don't use spaces_ to intend code. This makes it extremely hard to navigate through code using the arrow keys. Use Tabs instead

### 2. Check strict

Always use strict var checks to check not only value, but the type too. This ensures that wrong var types can't move through code and make problems later on, where they're hard to backtrace.

<pre>
if ( 'some string' === $string )
if ( 42 !== $integer )
</pre>

### 3. Uppercase for Constants and nothing else

Please don't use Uppercase letters for pseudo constants like `false/true/null`.

### 4. Avoid Cammelcase function names

All the function names are meant to be written in lowercase letters and separated by underscores.

<pre>
// Right:
public function my_lowercase_function_name() { [...] }
// Wrong:
public function MyCammelCaseFunctionName() { [...] }
</pre>

### 5. Space useage

We use a lot of spaces to better separate code and avoid overlooking a negotiation like `!` in front of a var or similar.

<pre>
// Space before and after negotiations
if ( ! $condition )
// Spaces before and after round brackets
foreach ( $args as $arg )
// No space between else and if and class methods/vars
elseif ( $this->whatever )
// No space between "self" and "::" for static class methods or vars
elseif ( self::$whatever )
</pre>

### 6. Brackets on new lines

This only is valid for `.php` and `.js`, but _not_ for `.css` files.

Even if this stretches code in length, it's a much better reading experience, so we decided to move brackets on the same intend level as their switches, function names, etc.

<pre>
if ( condition ) 
{
	action1();
} 
elseif ( condition2 ) 
{
	action2a();
	action2b();
}
</pre>

You can avoid brackets, in the following cases:

<pre>
// Only one following line, that's longer then the first line
foreach ( $args as $arg )
	$array[] = strtolower( $arg );
</pre>


### 6. Vars in strings

As our IDEs (PhpStorm & Eclipse) as well as the Github syntax highlighter show vars much better this way, you should wrap `$vars` in double quotes and rounded brackets instead of connecting strings with dots.

<pre>
// Right: 
$var_b = strtoupper( $var_b );
$output = "Some example {$var_b} string";
// Wrong:
$output = 'Some example ' . strtoupper( $var_b ) . ' string';
</pre>

### 7. Jedi coding

Please always put the value to check in front of the var that you want to check against.

<pre>
// Right:
if ( 'string' === $string ) { [...] }
// Wrong:
if ( $string === 'string' ) { [...] }
</pre>