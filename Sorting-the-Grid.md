The grid can be configured to allow a user to sort the data. As with any grid page update, the sorting is handled by the grid if no .get function is provided as a property of the .dataSource attribute of the grid's config object, or delegated to the .get function if present. To sort the grid, a user click's a header column. The first time a header column is clicked, the grid data will be sorted in ascending order. Clicking the same header column a second time will sort the data in descending order. Finally, if the header column is clicked a third time, the data will no longer be sorted by that column.

There are two ways to allow for sortable grid data:

1) The [grid config object](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration) passed to the createGrid function can have a .sortable property set to 'true'. This will turn sorting on for all columns in the grid.

2) An individual column defined in the .columns property of the [grid config object](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration) can have a .sortable property set to 'true'. This will turn sorting on for this column only.

In both cases, if a .sortable property is not provided, it will default to false.

Generally, a column's .sortable property value will take precedence over that of the config's .sortable property, except in cases where the config's .sortable property is set to true, and a column has no .sortable property; in this case, it is assumed the column should be sortable.

Because a column's .sortable property takes precedence, you can turn sorting on for all grid columns, but then turn it off for a select few by setting the .sortable property for all non-sortable columns to false.