# Current improvements

* Development of a test-suite to remove as many bugs as possible.
* Write a quick-start tutorial.

# Next steps

* Perform additional tests against injection.
* Add all the tests as examples in the wiki.

# Ideas for the future

* Adding new functions (support of dates, etc.)
* Pretty parsing option.

# Achieved

## 16 January 2015

### Better way to organize the parsers.

The data structure has been re-worked to use phantom type.
The driver (MariaDb, PostgreSQL, SqLite) is defined as the phantom type.

With this data-structure the parser class can detect which parser to use.
Instead of multi-parameters type classes, parsers are now defined as records types.

### Closer syntax

When a SQL keyword is also used in Haskell, it's now followed by "_", so for example: "where_".

# Abandoned

## 16 January 2015

### Using of lens for the construction of the queries

Have the association of the different parts of the SQL query using lenses, so one can write the following:

`  select ["id", "name"]
   & from "table1"
  & where_ ("id" > (1::Int))`

Where "&" is the backward function application.

_This was an all nice idea, but the problem is the types when you try to compose the result of orderBy with a limit, because now orderBy function is a partially applied lens!!!_

### Closer syntax

Functions part of the prelude overwritten, so one can write directly in the natural way ">", "<", etc.

_This was a bit of a crazy idea..._