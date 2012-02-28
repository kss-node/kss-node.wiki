# kss-node Module API

`require('kss')` returns two functions and three classes. In most cases, you'll only need to use `kss.traverse()` directly, but you may need `kss.parse()` at some stage.

## Functions

### traverse(directory, options, callback)

Parses the contents of a directory and returns an instance of *KssStyleguide*. If you want to parse anything other than LESS/CSS files then you'll want to use `options.mask` to target a different set of file extensions. Using this function essentially saves time locating and loading the files yourself, and then calls `parse()` on all of them for you.

    kss.traverse('./stylesheets', { mask: '*.css' }, function(err, styleguide) {
    	if (err) throw err;

    	styleguide.section('2.1.1')                     // <KssSection>
    	styleguide.section('2.1.1').modifiers(':hover') // <KssModifier>
    	styleguide.section('2.1.1').modifiers()         // [<KssModifier>]
    });

### parse(content, options, callback)

Parses a string of CSS to generate a styleguide. As with `traverse()`, the callback returns an instance of *KssStyleguide*.

    kss.parse(cssString, { mask: '*.css' }, function(err, styleguide) {
    	if (err) throw err;

    	styleguide.section('2.1.1')                     // <KssSection>
    });

## kss.KssStyleguide

This class contains all of the  for the data returned by `kss.traverse`, and an instance of this is the second parameter provided in its callback. For the time being, it offers one method which is used to access each styleguide section:

### section(query)

Used to access each section of the styleguide. There's a few ways to use this method:

* `section()` returns all of the sections in an array.

Using strings:

* `section('2')` returns Section 2.

* `section('2.*')` returns Section 2 *and all of its descendants*.

* `section('2.x')` returns Section 2's children only.

* `section('2.x.x')` returns Section 2's children, and their children too.

Or Regular Expressions:

* `section(/2\.[1-5]/)` returns Sections 2.1 through to 2.5. (Regular expressions are exact matches only for the time being.)

## kss.KssSection

`KssSection` is returned either individually or in an array after calling `section()`, and provides a couple of methods to access its data. 

### header()

Returns the section's header, i.e. the first line in the description.

### description()

Returns the section's description. *Note: If the `multiline` option is disabled this will include the header also*. 

### modifiers(query)

Get a section's modifiers. Different arguments will yield different results:

* `modifiers()`: Pass nothing to return all of the section's modifiers in an array.

* `modifiers(n)`: Use a number to return the section's Nth modifier.

* `modifiers('name')`: Use a string to return a specific modifer by name.

### deprecated()

Returns a boolean reflecting whether or not the section is considered deprecated.

### experimental()

Returns a boolean reflecting whether or not the section is considered experimental.

### reference()

Returns the reference number of this section in the styleguide.

### markup()

Returns the section's markup as it was written in the comments. If there isn't any markup for the section, this will just return false.

## kss.KssModifier

`KssModifier` is returned either individually or in an array after calling `modifiers()`, and provides a few of methods to access its data.

### name()

Returns the name of the modifier. (e.g. ':hover', '.primary', etc.)

### description()

Returns the description of the modifier.

### section()

Returns the section this modifier belongs to, as an instance of `KssSection`.

### className()

Returns the class name(s) that modifier should use in the styleguide. Used in generated styleguides, and will take care of pseudo-classes too.

### markup()

Returns the HTML markup used to render this modifier. Equivalent to `KssSection.markup`, however will replace `{$modifiers}` and make it appropriate for this specific modifier.