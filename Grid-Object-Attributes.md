    var gridData = {
        sortable: true,                //Denotes whether the grid should be sortable - false by default
        reorderable: true,             //Denotes whether the grid should reorderable - false by default
        groupable: true,               //Denotes whether the grid should be groupable - false by default
        filterable: true,              //Denotes whether the grid should be filterable - false by default
        pagingOptions: [25, 50, 100],  //The options for the page size selector
        pageSize: 50,                  //The number of rows in a page
        columns: {
            Col1: {
                title: "Column 1",     //The displayed name of the column in the grid
                filterable: true,
                editable: true,        //Allows the cells in this column to to be edited
                width: 160,            //The width of the column. Auto-sized if not specified.
                cellClassList: ["custom-class", "anotherOne"],    //Additional classes to add to each cell in this column
                columnClassList: ["custom-class"]                 
            },
            Col2: {
                type: "string",        //The type of the data; defaults to string
                width: 180,
                validation: {          //Validation object for this column, run when user in-line edits the data.
                    required: true,
                    customRules: {
                        maxValue: function maxValue(callback) {
                            if ($(this).val() >= 10)
                                callback (false, "You must select a lower value.", 150);
                            else
                                callback(true);
                        }
                    }
                }
            },
            Col3: {
                type: "time",
                template: "{{data}} hour(s)",    //The template for displaying the data in the grid.
                selectable: true,                //Allows the cells in this column to be selectable
                options: ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10"],   //Options that appear in the selector
                width: 160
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
    };
