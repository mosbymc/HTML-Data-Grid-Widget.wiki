    var gridData = {
        sortable: true,                //denotes whether the grid should be sortable - false by default
        reorderable: true,             //denotes whether the grid should reorderable - false by default
        groupable: true,               //denotes whether the grid should be groupable - false by default
        filterable: true,              //denotes whether the grid should be filterable - false by default
        pagingOptions: [25, 50, 100],  //the options for the page size selector
        pageSize: 50,                  //the number of rows in a page
        columns: {
            Col1: {
                title: "Column 1",     //The displayed name of the column in the grid, if not specified, the name of the column object is used.
                filterable: true,
                editable: true,
                width: 160,
                cellClassList: ["custom-class", "anotherOne"],
                columnClassList: ["custom-class"]
            },
            Col2: {
                type: "string",
                width: 180,
                validation: {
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
                measurement: "hours",
                template: "{{data}} hour(s)",
                selectable: true,
                options: ["1", "2", "3", "4", "5", "6", "7", "8", "9", "10"],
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
