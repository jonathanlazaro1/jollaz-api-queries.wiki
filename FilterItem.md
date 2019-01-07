This class represents the filter item to be applied in a query. Each FilterItem "says" that you want to filter some property in a class checking if any property values match with a criterion using some criteria.

## Properties

### Name
The property name where the filter will be applied.
* You can access nested properties by using dot (.) (e.g. ContactInfo.Email).
* You cannot access nested properties in collections (e.g. Addresses.AddressLine1).

### Parameter
Filtering parameter. This is what you check your property's values against. Must be from a primitive data type that can be safely casted to the property type.

### MatchCase
Defines if the filter must consider or not the difference between upper and lowercase letters. Works only with string properties checks, being ignored to other data types. 

When not supplied, default value is false.

### Not
Defines if the filter will be inverted, or if the result will be the opposite of what was supplied to the filter.

_e.g. A filter Name Equals "John", with the Not property = true, will check for any Name values that are NOT equal to John._

When not supplied, default value is false.

### [Criterion](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/FilterCriterion)

Filter criterion by which parameter will be checked against the value of the property. At this moment, it can be null if you want to perform a "collection count equals" filtering (this probably will change soon).

## Use case
Supposing you want to filter a [person](https://github.com/jonathanlazaro1/jollaz-api-queries/wiki/The-Person-class) query by any items where the property "Name" contains the word "john". This is how you will create an FilterItem object representing this filter:

* Name: "Name" (the name of the property)
* Parameter: "john"
* Criterion: FilterCriterion.StringContains
* MatchCase: false when not specified