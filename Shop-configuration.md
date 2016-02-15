Each shop has a configuration file in the shop configuration directory with an arbitrary name.

The following global keys are currently in use:
* `name`: Name that is displayed in the menu and used in the URL

## Parsing regexes
Regexes follow the [Perl extended format](http://www.boost.org/doc/libs/1_60_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html).

The following regexes should be defined in each shop:
* `input_url_regex`: used to parse the URL pasted on the web interface
* `page_regex`: used to parse the page that is returned by the webshop when making a GET-request to the pasted URL

The following [named captures](http://www.boost.org/doc/libs/1_60_0/libs/regex/doc/html/boost_regex/syntax/perl_syntax.html#boost_regex.syntax.perl_syntax.named_subexpressions) are available:
* `number`: the shop-specific item number, which is usually found in the URL like "...&articleid=12345"
* `number2`: an optional second id for shops which have two separate sets of IDs
* `title`: the item title as displayed in the header of the page
* `price`: the number-only part of the price

## Output templates
Output templates are formatted according to the [Boost format specification](http://www.boost.org/doc/libs/1_60_0/libs/format/doc/format.html#syntax).

Parameters in output templates are referenced by numbers:
* `%1%`: running number for each item starting with 0
* `%2%`: the `number` obtained from the regexes
* `%3%`: the `number2` obtained from the regexes
* `%4%`: the number how many items of this type are requested

The following output templates are available:
* `item_image_template`: used to get a thumbnail image for article listings
* `basket_form.item_template`: template that is repeatedly inserted into `basket_form.form_template` once for each item

`basket_form.form_template` has only one placeholder (`%1%`), which is replaced by the concatenation of all instantiations of `basket_form.item_template`. It is should include some kind of `<form>` and `<input type="submit"/>` tag (or equivalent) that puts the items into the user's cart.