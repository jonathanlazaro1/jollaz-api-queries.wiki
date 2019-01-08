Operators are used to merge filters and/or expressions. They are basically logical operators.

To better explain why you need operators, let's say you have two [[filters|FilterItem]]: Filter1 is *a equals b*, and Filter2 is *c contains d*, so it's uncertain how to bind these two.
* Filter1 *and* Filter2?
* Filter1 *or* Filter2? 
* Filter1 *xor* Filter2?

That's the problem FilterOperators solve.

The same logic above applies to [[expressions|FilterExpression]]. If you have a Expression1, containing two FilterItems, and a Expression2, containing three, it's neccessary to specify how to bind them, e.g. Expression1 or Expression2, etc.

# The Operators
### And
Logical operator "AND".

### Or
Logical operator "OR".

### Xor
Logical operator "XOR" (OR exclusive).