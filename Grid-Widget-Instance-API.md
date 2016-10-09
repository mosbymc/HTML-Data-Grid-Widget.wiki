Right now this is just a list of the available methods exposed on the grid widget instance DOM element API. I will eventually get around to actually providing documentation of these methods. For now, I will just say that these
are exposed through whatever DOM element you used to initialize the grid widget on the 'grid' property. Say you used a div with an id of 'data' as the container for the grid. You'd access these methods like so:

````javascript
var widget = document.getElementById('data');
widget.grid.*
````

Where * is the name of any API method or property.

### Properties ###
 - **selected**: Gets or sets the 'selected' rows/cells in a grid

**The following two properties are getters only. Note that they may be changed to methods in the future.**
 - **activeCellData**: Returns the DOM element that is currently being edited as well as metadata about its location in the grid
 - **selectedData**: Gets the data from the 'selected' rows/cells in a grid


### Methods ###

 - **exportToExcel**: Programatically export the grid's data as an excel file
 - **bindEvents**: Binds event handlers to specific events that the grid emits
 - **unbindEvents**: Unbinds an event handler from the specified event
 - **removeAllEventHandlers**: Removes all event handler bindings
 - **getHandledEvents**: Returns a list of grid events that currently have one or more event handlers
 - **getAvailableEvents**: Returns a list of grid events
 - **hideColumn**: Programatically hides a column in the grid
 - **showColumn**: Programatically displays a hidden column in the grid
 - **addColumn**: Adds a new column to the grid
 - **addRow**: Adds a new row to the grid
 - **getAggregates**: Returns the grid's aggregate data
 - **getCurrentPageData**: Returns the grid's current page's data
 - **getCurrentDataSourceData**: Returns the grid's current page's data source data
 - **updatePageData**: Updates the current page's data
 - **updateRowData**: Updates a specific row's data
 - **updateCellData**: Updates a specific cell's data
 - **removeSelection**: Programatically removes the user's selection from the grid
 - **destroy**: Destroys a grid instance
