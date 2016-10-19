**Grid Initialization**

To initialize a grid on your webpage, you must call the "createGrid" function on the grid object and pass in your metadata object as well as the HTML element that should contain the grid. The HTML element you choose should be able to contain a Table as a child, but other than that, it doesn't really matter what type of element you set as the container. Because the grid runs on JQuery, you can pass either a basic HTML element, or a JQuery wrapped element; either way works.

**Calling the "createGrid" function:**
````javascript
    grid.createGrid(gridMetaData, document.getElementById('gridContainer'));
````
**Grid Metadata Object**

The metadata object only needs a couple of attributes in order for the grid to function on a basic level. This section of documentation will describe what is needed as a minimum for the grid to operate. The following wiki pages will cover the additional attributes such as paging and sorting.

Let's say you wanted a three column grid with the column names: "Col1", "Col2", and "Col3". And you wanted to preform server-side paging. This is the metadata object you'd need to send to the grid in the create function above.
````javascript
    {
    ...
        columns: {
            Col1: {
            },
            Col2: {
            },
            Col3: {
            }
        },
        dataSource: {
            get: function getGridData(obj, callback){
                $.ajax({
                    url: "http://yourhost.com/getgriddata",
                }).done(function(data){
                    callback(data);
                });
            }
        }
    ...
    }
````

The column names are used not only as the display name in the table, but also for binding your data model to each column. If you were to return an array where each model had no properties called "Col1", "Col2", or "Col3", then nothing would be bound to the grid and it would appear empty. This is true regardless of whether you are doing server-side or client-side functionality. The attributes on your data models in your data array must match exactly the names of the columns you specified to the grid in during initialization.

Client-side initialization is very similar to server-side, except rather than including a "get" attribute on the dataSource object, you include a "data" attribute that contains an array of your models to be displayed in the grid.
````javascript
    {
    ...
        columns: {
            Col1: {
            },
            Col2: {
            },
            Col3: {
            }
        },
        dataSource: {
            data: [
                {
                    Col1: 1,
                    Col2: "someValue",
                    Col3: 2
                },
                {
                    Col1: 2,
                    Col2: "someOtherValue",
                    Col3: 1
                }
            ]
        }
    ...
    }
````

Find out more about grid configuration [here](https://github.com/mosbymc/HTML-Data-Grid-Widget/wiki/Grid-Configuration).