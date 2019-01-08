This class method allows query sorting based on a data request. Since the selection will alter the IQueryable class type signature, this method returns a new  IQueryable\<dynamic\> collection, which can be consumed by using the methods contained in [Linq Dynamic](/StefH/System.Linq.Dynamic.Core) package.

## Usage
`
    var dynQuery = myQuery.SelectByDataRequest(myDataRequest);
`

## Parameters

### IQueryable\<T\> query
The query where the selecting will be applied.

### [[DataRequest|DataRequest]] dataRequest
The data request, which contains the [[property names|DataRequest#select]] that will be selected to the new query.