This class represents an expression, which is defined by a number of filters and its operators. All the expression filters are applied together.

Suppose you have three filters: *a equals b* **and** *c not equals d*, that you want to apply together, and a third *e contains f*, whose data will be useful even if the first two don't match any result. Your expression looks like:

(**a  ==  b**  &&  **c  !=  d**) || (**e  ⊃  f**)

This is not possible to do using filters, since its operators (that go in DataRequest) define the relation from one to another, like this:

**a  ==  b**  &&  **c  !=  d** || **e  ⊃  f**

That's what a FilterExpression solve. You can think of it as being a set of parenthesis grouping FilterItems. In the case above, you could create a FilterExpression grouping a/b and c/d conditions, and another to e/f.

The operators between filters are defined in the expression itself. The operators to combine the Expressions will be in the [[DataRequest|DataRequest#operators]].

## Properties

### [[Filters|FilterItem]]
Collection of expression's filters.

### [[Operators|FilterOperator]]
Collection of expression's operators. They are used to merge Expression's filters.

The Expression's operators are to a different purpose than the ones in [[DataRequest|DataRequest#operators]]. Expression's operators are used to define the relation between its filters, while the DataRequest ones are used to define the relation between DataRequest's filters/expressions.
