This class represents the ordering to be applied in a query. You need to provide the property name and the direction (ascending/descending).

## Properties

### Name
The name of the property that you want to order the query by.
* You can order by nested properties by using dot (.) (e.g. ContactInfo.Email).
* You cannot order by nested properties in collections (e.g. Addresses.AddressLine1).

### Descending
Defines if the ordering will be applied in descending order. If not supplied, the default value is false (ascending).