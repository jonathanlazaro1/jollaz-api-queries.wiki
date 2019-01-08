The DataRequest object is the object coming from the outside world to ask for you data to consuming. It says basically by what properties we want to filter, by what property's values, using which conditions, and how to glue it all together.

## Properties

### [Filters](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterItem)
An array of FilterItem objects. They define by which fields the data consumer wants to filter, using what parameter and criteria. 

Using More than one filter will require one FilterOperator to each new FilterItem added, so we can know how the data consumer wants its filters to be combined.

_Note: Filters are ignored if one or more Expressions are present._

### [Expressions](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterExpression)
A collection of Expression objects. Using more than one expression will require one FilterOperator to each new FilterExpression added, so we can know how the data consumer wants its expressions to be combined.

### [Operators](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterOperator)
Operators are used to:
* Binding Expressions, if there are more than one of them, or
* Binding Filters, if there are more than one of them.

### [Ordering](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/OrderingItem)
A collection of OrderingItem objects. Each one translates to the query which field the data consumer wants to sort the data by, and in what direction (ascending/descending).

### Select
An array of strings, indicating to query what fields the data consumer wants in return.

## How to proccess a DataRequest?
You can proccess your query using the following methods separately:
* [[FilterByDataRequest||The-FilterByDataRequest-method]]
* [[OrderByDataRequest||The-OrderByDataRequest-method]]
* [[SelectByDataRequest||The-SelectByDataRequest-method]]

Also, you can automate the query processing using this two methods:
* [[Proccess||The-Proccess-method]]
* [[ProccessAndSelect||The-ProccessAndSelect-method]]