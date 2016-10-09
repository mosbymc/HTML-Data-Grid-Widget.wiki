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

When the user selects the filtering values, the grid will handle filtering the data if no .get function was supplied as part of the dataSource object in the metadata passed to the grid in the createGrid function via the grid config object. In this case, the grid will filter all the data it has been given, not just a single page's data, and display the first page of filtered data from the results. If a .get function was added to the dataSource object, then it will be called, passing along the 'requestObject' with the appropriate filtering values that were selected and a callback for supplying the grid with the filtered data once it has returned from the server. This works the same as any other server-side page content update.

**NOTE:** If you are using server-side paging with a JavaScript server, check out my [expression parser](https://github.com/mosbymc/ExpressionParser). It can handle both basic and advanced filter objects created by the grid and passed through the page request object.

#### Example of a filter applied to the grid data when using the advanced filtering functionality. Written in pseudo-JavaScript ####
````javascript
field1 >= 6 || field2 < 10/18/1982 || (field3.toLowerCase().indexOf('a string') > 0 && 
field4 === true && field5.toLowerCase().indexOf('some string value') < 1)
````

#### Note that more than one filter can be applied to the same grid column when using advanced filters. In addition, when using basic filters, predicates are never nested and all predicates are 'AND'-ed together. ####

In the example above, this filter would be applied to every row in the grid; those that return a truthy value would be displayed in the resulting filtered grid. Below is what the '.filters' property on the page request object would look like for the pseudo-JavaScript above.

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
                operation: 'lt'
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