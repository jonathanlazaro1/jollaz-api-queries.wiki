The DataRequest object is the object coming from the outside world to ask for you data to consuming. It says basically by what properties we want to filter, by what property's values, using which conditions, and how to glue it all together.

## Properties

### [Filters](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterItem)
An array of FilterItem objects. They define by which fields the data consumer wants to filter, using what parameter and criteria. 

Using More than one filter will require one FilterOperator to each new FilterItem added, so we can know how the data consumer wants its filters to be combined.

Note that Filters are ignored if Expressions if one or more Expressions are present.

### [Expressions](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterExpression)
An array of Expression objects. Each Expression has its own array of FilterItems and FilterOperators. You can think about the expression as a parenthesis surrounding FilterItems in order to grouping them. The FilterOperators in Expression help to bind the FilterItems together.

### [Operators](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterOperator)
Operators are used to:
* Binding Expressions, if there are more than one of them, or
* Binding Filters, if there are more than one of them.

### Ordering
An array of OrderingItem objects. Each one translates to the query which field the data consumer wants to sort the data by, and in what direction (ascending/descending).

### Select
An array of strings, indicating to query what fields the data consumer wants in return.