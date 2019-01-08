This class method allows query sorting based on a data request. It returns the query with the same type from original query with the sortings applied and ready to fetch.

## Usage
`
    myQuery = myQuery.OrderByDataRequest(myDataRequest);
`

## Parameters

### IQueryable\<T\> query
The query where the sorting will be applied.

### [[DataRequest|DataRequest]] dataRequest
The data request, which contains the [[ordering items|OrderingItem]] that will be applied to the query.