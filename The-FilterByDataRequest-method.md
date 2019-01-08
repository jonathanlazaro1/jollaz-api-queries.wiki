This class method allows query filtering based on a data request. It returns the query with the same type from original query with the filter applied and ready to fetch.

## Usage
`
    myQuery = myQuery.FilterByDataRequest(myDataRequest);
`

## Parameters

### IQueryable\<T\> query
The query where the filtering will be applied.

NOTE: *this method is a IQueryable class method; that's why it's ommited in the usage example above.*

### [[DataRequest|DataRequest]] dataRequest
The data request, which contains the [[filters|FilterItem]] or [[expressions|FilterExpression]] that will be applied to the query.