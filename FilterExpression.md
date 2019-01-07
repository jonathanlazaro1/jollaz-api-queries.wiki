This class represents an expression, which is defined by a number of filters and its operators. All the expression filters are applied together. You can think of it as being a set of parenthesis grouping FilterItems.

## Properties

### [Filters](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterItem)
Collection of expression's filters.

### [Operators](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterOperator)
Collection of expression's operators. They are used to merge Expression's filters.

The Expression's operators are to a different purpose than the ones in [DataRequest](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/DataRequest). Expression's operators are used to define the relation between its filters, while the DataRequest ones are used to define the relation between DataRequest's filters/expressions.
