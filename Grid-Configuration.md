````javascript
var gridData = {
    //sets the height of the grid. This value includes the header and footer, 
    //make sure to account for them.
    height: 400,

    //tells the grid to use validator.js (https://github.com/mosbymc/validator) 
    //for in-cell editing; defaults to false
    useValidator: true,

    //tells the grid to use formatter.js (https://github.com/mosbymc/inputformatter) 
    //for in-cell editing; defaults to false
    useFormatter: true,

    //makes the grid data sortable; works on client-side and server-side; defaults
    //to false
    sortable: true,

    //makes the grid columns reorderable; defaults to false
    reorderable: true,

    //makes the grid data groupable; works on client-side and server-side; defaults
    //to false
    groupable: true,

    //tells the grid to calculate and display group aggregates when the data is grouped;
    //defaults to false
    groupAggregates: true,

    //makes the grid data selectable; possible values: true, row, cell, multi-row, 
    //multi-cell; defaults to false
    selectable: 'multi-row',

    //allows grid data to be exported as an excel file via the grid menu in the toolbar;
    //defaults to false
    excelExport: true,

    //allows the display of grid columns to be toggled via the grid menu in the toolbar;
    //defaults to false
    columnToggle: true,

    //allows user to change number of rows per page, creates a drop-down in footer;
    //if no property is supplied, there are no page size options
    pagingOptions: [25, 50, 100],

    //Used to configure the options for the advanced filters; defaults to 'false' aka off
    advancedFiltering: {

        //Indicates the maximum number of filter groups that should be allowed; defaults to 5
        groupsCount: 4,

        //Indicates the maximum number of filters that can be applied; defaults to 10
        filtersCount: 8
    },

    //Used for nested/drill down grids. The 'drillDown' property can be a function
    //that returns a grid config object after retrieving the data for the drill down
    //from the server, or a just a normal grid config object. 

    //If the property is a
    //function, it is expected that the grid should handle all sorting, filtering,
    //grouping, and paging in the browser; i.e. the config file returned from the
    //function contains all the data for the specific drill down. 'drillDown' functions
    //receive the parent's row index and the parent row's model data as parameters, in
    //that order.

    //If the property is an
    //object, it works the same as the normal grid config object with respect to
    //sorting, filtering, grouping, and paging; if the dataSource property has a
    //'get' function for retrieving data from the server, then the grid will allow
    //the server to handle those functionalities. Otherwise, the grid looks for the data
    //for the drill down instance from the parent's data model. If this is the case, the
    //parent's data model must have a 'drillDownData' property on it which contains an
    //array of data for the the drill down. As in the primary grid, the drill down's
    //columns must match the property names for the data to be displayed.
    drillDown: {
        //In this example, the drillDown property is an object. So the object should be
        //another grid config file, like this one.

        //Note that drill down grids do not have use of the full functionality that a 
        //parent/primary grid has access to. Listed below are the grid functions that
        //drill down grids cannot use:
        //    - editable
        //    - groupable
        //    - selectable
        //    - drill downs

        //While drill down grids currently do not support the full functionality
        //that their parent's can, I do hope to eventually allow nested grids
        //to take full advantage of all grid functionalities.
    }

    //Tells the grid what type of aggregates each column should have.
    //If using server-side updates, the values of the aggregates must be provided.
    aggregates: {
        Service: {
            //Count the total number of 'Service' items
            type: "count"
        },
        Labor: {
            //Take the average value of cells in this column
            type: "average"
        },
        Cost: {
            //Take the max cell's value in this column
            type: "max"
        },
        Date: {
            //no aggregate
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
            //Display the total of all cells in this column
            type: "total"
        },
        Markup: {
            type: ""
        },
        //describes where to locate the aggregate display; currently 'top' is only option
        positionAt: "top"
    },

    //contains a collection of additional css classes to add to the table rows
    rows: {

        //add to every odd row; using 0-based indexing
        alternateRows: ["testAlt"],

        //add to every row
        all: ["testAll"]
    },

    //describes the columns that should be displayed in the grid
    columns: {
        //root level objects are the columns
        Service: {

            //makes this column filterable via a column menu
            filterable: true,

            //allows this column's data to be edited in-cell
            editable: true,

            //the pixel width of the column
            width: 160,

            //classes and styles to add to the header and table cells in this column
            attributes: {
                cellClasses: ["custom-class", "anotherOne"],
                style: "font: bold;",
                headerClasses: ["custom-class"]
            }
        },
        Customer: {
            //the type of data in the column; defaults to string
            type: 'string',
            width: 180
        },
        Phone: {
            type: 'string',
            editable: true,
            width: 130,
            //tells the formatter how to format user input when editing
            inputFormat: '{{###}}-{{###}}-{{####}}',
            //the displayed name for the column; defaults to the object's 
            //name if not provided
            title: 'Phone Number'
        },
        Labor: {
            type: 'number',

            //used to display the data in the cell; data is a number, 
            //but display in string format with ' hour(s)' appended to
            //every cell's data
            template: '{{data}} hour(s)',

            //standard numeric format
            format: 'n2',

            //allows in-cell editing via a drop-down control
            editable: 'drop-down',

            //options to display in the drop-down control
            options: ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10"],
            width: 160,

            //validation rules for the cells when editing; must be using the validator.js file
            validation: {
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

            //the format for the dates
            format: 'mm/dd/yyyy',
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

            //indicates whether to use 12 or 24 hour time; defaults to 24
            timeFormat: '12',

            //the format for the time
            format: 'hh:mm:ss'
        },
        Paid: {
            type: 'boolean',
            editable: true,
            filterable: true
        }
    },
    dataSource: {
        /*
          When using the grid with server-side paging/updates, a 'get' function must 
          be provided. This function will be called any time new data is needed for 
          the grid, such as paging, increasing/decreasing the page size, filtering, 
          sorting, grouping, etc.

         When using the grid on the client-side only, no such 'get' function is required. 
         Instead, a client-side grid will have a 'dataSource' property that contains the 
         entire collection of models to use for the data. The grid will perform all paging, 
         sorting, filtering, etc. In in-cell editing is allowed, users' changes to grid data 
         will be preserved and may be retrieved via the 'getCurrentDataSourceData' function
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
          This is akin to the 'get' function in that it is only required when 
          using the grid with server-side updates. When a user has updated the 
          data in one or more grid cells, they can then use the 'Save' button in 
          the toolbar to save their changes. If in-cell editing is not permitted, 
          then no 'put' function is required.

          Grids that are maintained on the client-side do not need this property.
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