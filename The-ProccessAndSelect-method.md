This class method allows you to create a [[DataResult]] from a query, passing a [[DataRequest]] and some additional parameters. Differently from [[Proccess|The-Proccess-method]] method, this method also proccesses the select part of DataRequest.

It returns a new DataResult object, with the paginated query, as described in DataResult's page. Since a selecting operation was perfomed on query, this query is from the type IQueryable\<dynamic\>.

## Usage
`
    var result = myQuery.ProccessAndSelect(myDataRequest, filtering: true, sorting: true);
`

## Parameters

### IQueryable\<T\> query
The query where the filtering will be applied.

NOTE: *this method is a IQueryable class method; that's why it's ommited in the usage example above.*

### [[DataRequest|DataRequest]] dataRequest
The data request, which contains the [[filters|FilterItem]] or [[expressions|FilterExpression]], [[sortings|OrderingItem]] and [[selects|The-SelectByDataRequest-method]] that will be applied to the query.

### bool filtering
Indicates if filtering will be perfomed on query. Defaults to *true*.

### bool sorting
Indicates if sorting will be perfomed on query. Defaults to *true*.