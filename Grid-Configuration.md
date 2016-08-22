````javascript
var gridData = {
    height: 400,  //sets the height of the grid. This value includes the header and footer, make sure to account for them.
    useValidator: true,  //tells the grid to use validator.js (https://github.com/mosbymc/validator) for in-cell editing
    useFormatter: true,  //tells the grid to use formatter.js (https://github.com/mosbymc/inputformatter) for in-cell editing
    sortable: true,     //makes the grid data sortable; works on client-side and server-side
    reorderable: true,  //makes the grid columns reorderable
    groupable: true,    //makes the grid data groupable; works on client-side and server-side
    groupAggregates: true,  //tells the grid to calculate and display group aggregates when the data is grouped
    selectable: 'multi-row',  //makes the grid data selectable; possible values: true, row, cell, multi-row, multi-cell
    excelExport: true,   //allows grid data to be exported as an excel file via the grid menu in the toolbar
    columnToggle: true,  //allows the display of grid columns to be toggled via the grid menu in the toolbar
    pagingOptions: [25, 50, 100],  //allows user to change number of rows per page, creates a drop-down in footer
    aggregates: {  //tells the grid what type of aggregates each column should have.
    //if using server-side updates, the values of the aggregates must be provided
        Service: {
            type: "count"
        },
        Labor: {
            type: "average"
        },
        Cost: {
            type: "max"
        },
        Date: {
            type: ""
        },
        Time: {
            type: ""
        },
        Paid: {
            type: "count"
        },
        Customer: {
            type: ""
        },
        Phone: {
            type: ""
        },
        Billed: {
            type: "total"
        },
        Markup: {
            type: ""
        },
        positionAt: "top"  //describes where to locate the aggregate display; currently 'top' is only option
    },
    rows: {  //contains a collection of additional css classes to add to the table rows
        alternateRows: ["testAlt"],  //add to every odd row; using 0-based indexing
        all: ["testAll"] //add to every row
    },
    columns: {  //describes the columns that should be displayed in the grid
        Service: {  //root level objects are the columns
            filterable: true,  //makes this column filterable via a column menu
            editable: true,    //allows this column's data to be edited in-cell
            width: 160,        //the pixel width of the column
            attributes: {     //classes and styles to add to the header and table cells in this column
                cellClasses: ["custom-class", "anotherOne"],
                style: "font: bold;",
                headerClasses: ["custom-class"]
            }
        },
        Customer: {
            type: 'string',  //the type of data in the column; defaults to string
            width: 180
        },
        Phone: {
            type: 'string',
            editable: true,
            width: 130,
            inputFormat: '{{###}}-{{###}}-{{####}}',  //tells the formatter how to format user input when editing
            title: 'Phone Number'   //the displayed name for the column; defaults to the object's name if not provided
        },
        Labor: {
            type: 'number',
            template: '{{data}} hour(s)',  //used to display the data in the cell; data is a number, but display in string format
            format: 'n2',  //standard numeric format
            editable: 'drop-down', //allows in-cell editing via a drop-down control
            options: ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10"], //options to display in the drop-down control
            width: 160,
            validation: {  //validation rules for the cells when editing; must be using the validator.js file
                required: true,
                customRules: {
                    maxValue: function maxValue(callback) {
                        if ($(this).val() >= 10)
                            callback(false, "You must select a lower value.", 150);
                        else
                            callback(true);
                    }
                }
            }
        },
        Cost: {
            type: 'number',
            format: '0C2',
            filterable: true,
            editable: true,
            width: 150,
            validation: {
                required: true,
                customRules: {
                    maxCost: function maxCost(callback) {
                        if (this.value > 1500)
                            callback(false, "Total cost cannot exceed $1500.00.", 200);
                        else
                            callback(true);
                    },
                    minCost: function minCost(callback) {
                        if (this.value > 1500)
                            callback(false, "Total cost cannot be less than $1500.00.", 200);
                        else
                            callback(true);
                    }
                }
            }
        },
        Billed: {
            type: 'number',
            format: '0C2',
            editable: true,
            width: 155,
            validation: {
                required: true,
                customRules: {
                    maxBilled: function maxBilled(callback) {
                        if (this.value > 1500)
                            callback(false, "Total billing cannot exceed $1500.00.", 200);
                        else
                            callback(true);
                    }
                }
            }
        },
        Markup: {
            filterable: false,
            type: "number",
            width: 140,
            editable: true,
            title: "Parts Markup",
            format: '0P2'
        },
        Date: {
            filterable: true,
            type: 'date',
            width: 180,
            editable: true,
            format: 'mm/dd/yyyy', the format for the dates
            validation: {
                required: true,
                customRules: {
                    dateValidation: function dateValidation(callback) {
                        var userDate = new Date($(this).val());
                        var timezone = userDate.getTimezoneOffset();
                        var trueTime = new Date(userDate.getTime() + (timezone*60000));
                        if (trueTime > new Date())
                            callback(false, "You cannot select a future date.", 200);
                        else
                            callback(true);
                    }
                }
            }
        },
        Time: {
            title: "Check-in Time",
            filterable: true,
            type: "time",
            width: 150,
            editable: true,
            timeFormat: '12',     //indicates whether to use 12 or 24 hour time; defaults to 24
            format: 'hh:mm:ss'  //the format for the time
        },
        Paid: {
            type: 'boolean',
            editable: true,
            filterable: true
        }
    },
    dataSource: {
        /*
          When using the grid with server-side paging/updates, a 'get' function must be provided. This function
          will be called any time new data is needed for the grid, such as paging, increasing/decreasing the page
          size, filtering, sorting, grouping, etc.

         The using the grid on the client-side only, no such 'get' function is required. Instead, a client-side
         grid will have a 'dataSource' property that contains the entire collection of models to use for the
         data. The grid will perform all paging, sorting, filtering, etc. In in-cell editing is allowed, users'
         changes to grid data will be preserved and may be retrieved via the 'getCurrentDataSourceData' function
         on the grid widget instance DOM element.
       */
        get: function _getGridData(req, cb) {
            $.ajax({
                type: 'GET',
                url: '../grid/getpage',
                data: req,
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                success: function _success(json) {
                    var tmp = json;
                    cb(json);
                }
            })
            .done(function pageDataSuccessCallback(data) {
                cb(data);
            })
            .fail(function pageDataFailureCallback(){
                cb();
            });
        },
        /*
          This is akin to the 'get' function in that it is only required when using the grid with server-side
          updates. When a user has updated the data in one or more grid cells, they can then use the 'Save'
          button in the toolbar to save their changes. If in-cell editing is not permitted, then no 'put'
          function is required.

          Client-side grids do not need this property.
        */
        put: function _updateGridData(req, cb) {
            $.ajax({
                type: 'POST',
                url: '../grid/updateData',
                data: JSON.stringify(req),
                contentType: "application/json; charset=utf-8",
                dataType: "json",
                success: function _success(json) {
                    var tmp = json;
                    cb(json);
                }
            });
        }
    }
};
````