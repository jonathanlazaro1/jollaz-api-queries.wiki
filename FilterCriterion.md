# FilterCriterion
Criterion to be used when applying a filter. There are several predefined types.

## Equal
Property value is equal to parameter value. Can be used in all supported data types.

## LessThanOrEqual
Property value is equal or lesser than parameter value. Only number (int, decimal, etc), date/time (DateTime) data types and collection counts are supported.

## LessThan
Property value is lesser than parameter value. Only number (int, decimal, etc), date/time (DateTime) data types and collection counts are supported.

## GreaterThanOrEqual
Property value is equal or greater than parameter value. Only number (int, decimal, etc), date/time (DateTime) data types and collection counts are supported.

## GreaterThan
Property value is greater than parameter value. Only number (int, decimal, etc), date/time (DateTime) data types and collection counts are supported.

## StringContains
Property value contains the parameter value, specifically at the beginning of text. Only String data type is supported.

## StringStartsWith
Property value contains the parameter value, specifically at the beggining of text. Only String data type is supported.

## StringEndsWith
Property value contains the parameter value, specifically at the end of text. Only String data type is supported.

## NotNull
Property value is not null.