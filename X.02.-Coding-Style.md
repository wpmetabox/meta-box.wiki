The purpose of this document is to show contributors how the meta box class is written and should be extended. The idea behind this is _not_ to keep file sizes small, but to have files that are as _easily & fast_ readable as possible. So everybody who wants to understand the logic behind it or wants to contribute some bits to the code has nothing in her/his way.

## The 10 coding style rules

Please try to stick as much as possible to the following _rules_. No one will judge you, if you forgot about some rule somewhere, but please make our all live as easy as possible, so we don't need to get back and make coding style commits after you commited some valueable lines of code. 

**Thank you!**

### 1. Tabs, not Spaces

Please, _don't use spaces_ to intend code. This makes it extremely hard to navigate through code using the arrow keys. Use Tabs instead

### 2. Comments

* 1st) Document/Comment language is **always english**.
* 2st) Document **a lot**. It's always better to overdocument a method, than to not document it. If you think "it must be bad code, if I need to document it", then you're _wrong_. It's always easier to read what the idea is in plain english text, than to guess what somebody thought some lines of code should do. There're dozens of different ways to for e.g. interact with an array and contributers are on different levels of knowledge and have different habits of how to achieve some result. So: Comment and document your code for others.
* 3nd) Don't use `/**` for multiline comments inside methods/functions as the Github syntax highlighter would make it look like a functions docBlock

<pre>
// Comment a single line
// and the same goes for multilines inside functions or methods
# If you only want to comment something internal, please use this style of comment
# @internal helps as much as @todo or FIXME statements
# Use them if you want to mark something as improvement for a future version
# Some internal note for other developers for e.g. when you're stuck and other shall continue working on this
# Or if you found a @todo bug or FIXME possible minetrap and want to mark it.
</pre>

### 3. Check strict

Always use strict var checks to check not only value, but the type too. This ensures that wrong var types can't move through code and make problems later on, where they're hard to backtrace.

<pre>
if ( 'some string' === $string )
if ( 42 !== $integer )
</pre>

### 4. Uppercase for Constants and nothing else

Please don't use Uppercase letters for pseudo constants like `false/true/null`.

### 5. Avoid Cammelcase function names

All the function names are meant to be written in lowercase letters and separated by underscores. This does not count for `.js` function or var names.

<pre>
// Right:
public function my_lowercase_function_name() { [...] }
// Wrong:
public function MyCammelCaseFunctionName() { [...] }
</pre>

### 6. Space useage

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

### 7. Brackets on new lines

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


### 8. Vars in strings

As our IDEs (PhpStorm & Eclipse) as well as the Github syntax highlighter show vars much better this way, you should wrap `$vars` in double quotes and rounded brackets instead of connecting strings with dots.

<pre>
// Right: 
$var_b = strtoupper( $var_b );
$output = "Some example {$var_b} string";
// Wrong:
$output = 'Some example ' . strtoupper( $var_b ) . ' string';
</pre>

### 9. Jedi coding

Please always put the value to check in front of the var that you want to check against.

<pre>
// Right:
if ( 'string' === $string ) { [...] }
// Wrong:
if ( $string === 'string' ) { [...] }
</pre>

### 10. php docBlocks

In order to provide the best information for you (through your IDE), we add docBlocks to every function. We use line breaks between different parts of the blocks. To separate @type we use spaces instead of tabs as not every IDE plays well with tabs, even when it looks better with tabs.

<pre>
/**
 * Function/Method Name
 * Multiline explanation
 * [linebreak]
 * @param string $argument_name Explanation
 * [linebreak]
 * @return typeof $name Explanation
 */
</pre>