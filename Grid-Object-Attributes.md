    var gridData = {
        sortable: true,
        reorderable: true,
        groupable: true,
        filterable: true,
        pagingOptions: [25, 50, 100],
        pageSize: 50,
        columns: {
            Col1: {
                title: "Column 1",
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
