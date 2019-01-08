The DataRequest object is the object coming from the outside world to ask for you data to consuming. It says basically by what properties we want to filter, by what property's values, using which conditions, and how to glue it all together.

## Properties

### [[Filters|FilterItem]]
A collection of FilterItem objects. They define by which fields the data consumer wants to filter, using what parameter and criteria. 

Using More than one filter will require one FilterOperator to each new FilterItem added, so we can know how the data consumer wants its filters to be combined.

_Note: Filters are ignored if one or more Expressions are present._

### [[Expressions|FilterExpression]]
A collection of FilterExpression objects. Using more than one expression will require one FilterOperator to each new FilterExpression added, so we can know how the data consumer wants its expressions to be combined.

### [[Operators|FilterOperator]]
A collection of FilterOperator objects. Operators are used to:
* Binding Expressions, if there are more than one of them, or
* Binding Filters, if there are more than one of them.

### [[Ordering|OrderingItem]]
A collection of OrderingItem objects. Each one translates to the query which field the data consumer wants to sort the data by, and in what direction (ascending/descending).

### Select
A collection of strings, indicating to query what fields the data consumer wants in return.

## How to proccess a DataRequest?
In order to allow you to apply the filter/ordering/sorting your query without depending from a [[DataResult|DataResult]], there are the following three class methods:
* [[FilterByDataRequest|The-FilterByDataRequest-method]]
* [[OrderByDataRequest|The-OrderByDataRequest-method]]
* [[SelectByDataRequest|The-SelectByDataRequest-method]]

The first two methods return an IQueryable object that is from the same type as the current IQueryable one. Since they are all class methods, you can proccess your query in sequence this way:

`
    myQuery = myQuery.FilterByDataRequest(dataRequest).OrderByDataRequest(dataRequest);
`

SelectByDataRequest, in contrast, returns a dynamic IQueryable object, so it's not possible to chain it in the sequence above. But it's also a class method, so you can use it this way:

`
    var dynQuery = myQuery.FilterByDataRequest(dataRequest).OrderByDataRequest(dataRequest).SelectByDataRequest(dataRequest);
`

Also, you can automate the query processing using this two methods:
* [[Proccess|The-Proccess-method]]

This method will return a [[DataResult|DataResult]] object with an IQueryable collection, its type being the same as the current IQueryable one.
* [[ProccessAndSelect|The-ProccessAndSelect-method]]

This method will return a [[DataResult|DataResult]] object with a dynamic IQueryable collection.