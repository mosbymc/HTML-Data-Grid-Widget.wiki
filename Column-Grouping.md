The grid can be configured to allow the data to be grouped by multiple columns. To utilize this option, the .groupable property at the top level of the [grid config object](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration) must be set to true; it will default to false if not set.

When column grouping has been turned on for a grid, a div will be placed above the grid header and all columns will have a drag handler that allows them to be dragged and dropped onto the div. When a column header is dropped onto the grouping div, the grid will either handle grouping the data itself, or it will call the .get function property on the .dataSource property of the grid config object passed to the .createGrid function if it is provided.

If you are handling page updates yourself, the grid expects the same form of data that it received during initialization; i.e. an array of models with the same properties. The only difference is that the data is sorted in ascending order by the column(s) that the data is being grouped on.

After the grid creates the updated page view, a user may click on the grouped column(s) in the grouping div to reverse the sort order. The data is always grouped in ascending order when a column is first dropped on the div. The first time a user clicks the dropped column, the sort grid will send a new request for page data (if you are handling the page updates yourself, otherwise the grid will handle it internally), but this time the data should be sorted in descending order.

Each column header dropped onto the grouping div will also have a 'X' icon the user can click to remove a specific column from the grouping div and stop grouping the data by that column. When a user clicks this icon, the grid expects another page update. As always, if the .get function was provided, the grid will call that function to get the new page data, otherwise it will be handled by the grid itself.

... more to come...