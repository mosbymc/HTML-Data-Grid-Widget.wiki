To make the grid filterable on the values of a given column, add a "filterable" attribute to that column's metadata that is sent to the grid in the .create() function. Set the attribute to true. This will create the column with a small icon on the left side, that, when clicked, will open a modal where filtering options are displayed. The options available are dependent on the "type" of data in the column which is also specified in the column's metadata. If no type is given, it is assumed to be of type "string".

#### Example of the column definition in the [grid config object](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration) ####
````javascript
    {
        ...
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
````

When the user selects the filtering values, the grid will handle filtering the data if no .get function was supplied as part of the dataSource object in the metadata passed to the grid in the createGrid function via the grid config object. In this case, the grid will filter all the data it has been given, not just a single page's data, and display the first page of filtered data from the results. If a .get function was added to the dataSource object, then it will be called, passing along the "requestObject" with the appropriate filtering values that were selected and a callback for suppling the grid with the filtered data once it has returned from the server. This works the same as any other server-side page content update.

#### Example of the 'filters' property on the request object sent to the 'get' function of the grid's .dataSource property on the [grid config](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration). ####

````javascript
{
    ...
    filters: {
        conjunct: 'or',
        filterGroup: [
            {
                dataType: 'number',
                field: 'field1',
                value: 6,
                operation: 'gte'
            },
            {
                dataType: 'date',
                field: 'field2',
                value: '10/18/1982',
                operation: 'gte'
            },
            {
                conjunct: 'and',
                filterGroup: [
                    {
                        dataType: 'string'
                        field: 'field3',
                        value: 'a string',
                        operation: 'ct'
                    },
                    {
                        dataType: 'boolean',
                        field: 'field4',
                        value: true,
                        operation 'eq'
                    },
                    {
                        dataType: 'string',
                        field: 'field5',
                        value: 'some string value',
                        operation: 'neq'
                    }
                ]
            },
        ]
    }
    ...
}
````

[Click here](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Filtering-Operations) to view the various allowable filtering operations and their JavaScript translations.