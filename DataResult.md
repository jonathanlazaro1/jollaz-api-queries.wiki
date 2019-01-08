This class represents the result of a [[DataRequest]] that was applied to a query. It can be from the same type of the original query, if none selecting was made. Otherwise, it won't be typed, in order to allow the dynamic query to be fetched.

Its query is paginated, in the same way as requested by the DataRequest (**if** pagination data are valid, otherwise some default values are assumed. You can read more about it next).
## Properties

### ItemsTotal
Number of query total items, before pagination.

### ItemsPerPage
How many items per page are in results.

*If the request comes with a number of items per page lesser than 1, this will become automatically 1.*

### PageCount
Total pages count. This is calculated automatically using the formula: (ItemsTotal / ItemsPerPage).

### CurrentPage
The data page where the query are currently.

* *If the request comes with a current page number lesser than 1, this will become automatically 1.*

* *If the request comes with a current page number greater than the calculated in PageCount property, this will assume automatically the PageCount value.*

### Items
The IQueryable collection that will be returned. It's paged by the values contained in ItemsPerPage and CurrentPage. Query type can be known or not, as explained above.