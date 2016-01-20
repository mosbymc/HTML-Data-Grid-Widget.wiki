To make the grid filterable on the values of a given column, add a "filterable" attribute to that column's metadata that is sent to the grid in the .create() function. Set the attribute to true. This will create the column with a small icon on the left side, that, when clicked, will open a modal where filtering options are displayed. The options available are dependent on the "type" of data in the column which is also specified in the column's metadata. If no type is given, it is assumed to be of type "string".

    {
        columns: {
            Col1: {
                filterable: true,
                type: "number"
            },
            Col2: {
                filterable: true,
                type: "string"
            },
            Col3: {
            }
        },
        ...
    }

When the user selects the filtering values, the grid will handle filtering the data if no .get function was supplied as part of the dataSource object in the metadata sent to the grid. In this case, the grid will filter all the data it has been given, not just a single page's data, and return the first page of filtered data from the results. If a .get function was added to the dataSource object, then it will be called, passing along the "requestObject" with the appropriate filtering values that were selected and a callback. This works the same as any other server-side page content update.

On the requestObject that is passed to the .get function will be three values related to the filter:
* .filteredOn = the column/field of data the grid has been filtered on
* .filterVal = the actual value against which the selected columns should be filtered
* .filterType = the type of filter that was selected in the drop-down (see below)

The modal that is created for each filterable column contains three