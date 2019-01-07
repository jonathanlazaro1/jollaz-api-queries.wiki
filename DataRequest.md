The DataRequest object is the object coming from the outside world to ask for you data to consuming. It has some essential properties:

## [Filters](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterItem)
An array of FilterItem objects. They define by which fields the data consumer wants to filter, using what parameter and criteria. Using More than one filter will require one FilterOperator to each new FilterItem added, so we can know how the data consumer wants its filters to be combined.

## Expressions
An array of Expression objects. Each Expression has its own array of FilterItems and FilterOperators. You can think about the expression as a parenthesis surrounding FilterItems in order to grouping them. The FilterOperators in Expression help to bind the FilterItems together.

## FilterOperators
FilterOperators are the same as logical operators. There are three of them: *AND*, *OR* and *XOR*. They will be needed to:
* Binding Expressions, if there are more than one of them, or
* Binding Filters, if there are more than one of them.

## Ordering
An array of OrderingItem objects. Each one translates to the query which field the data consumer wants to sort the data by, and in what direction (ascending/descending).

## Select
An array of strings, indicating to query what fields the data consumer wants in return. If it is empty, the resulting query will have the same fields as the original one.
