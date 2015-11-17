**Grid Initialization**

To initialize a grid on your webpage, you must call the "create" function on the grid object and pass in your metadata object as well as the HTML element that should contain the grid. The HTML element you choose should be able to contain a Table as a child, but other than that, it doesn't really matter what type of element you set as the container. Because the grid runs on JQuery, you can pass either a basic HTML element, or a JQuery wrapped element; either way works.

**Calling the "create" function:**

    grid.create(gridMetaData, document.getElementById('gridContainer'));

**Grid Metadata Object**

The metadata object only needs a couple of attributes in order for the grid to function on a basic level. This section of documentation will describe what is needed as a minimum for the grid to operate. The following wiki pages will cover the additional attributes such as paging and sorting.

    {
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
                    url: "http://localhost:3322/getdata",
                }).done(function(data){
                    callback(data);
                });
            }
        }
    }